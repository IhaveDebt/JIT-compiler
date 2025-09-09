use cranelift::prelude::*;
use cranelift_jit::{JITBuilder, JITModule};
use anyhow::Result;

// AST for arithmetic expressions
#[derive(Debug)]
enum Expr {
    Number(i64),
    Add(Box<Expr>, Box<Expr>),
    Mul(Box<Expr>, Box<Expr>),
}

fn compile_expr(
    expr: &Expr,
    builder_ctx: &mut FunctionBuilderContext,
    module: &mut JITModule,
) -> Result<*const u8> {
    let mut ctx = module.make_context();
    let int = module.target_config().pointer_type();
    
    // Define function signature: fn() -> i64
    ctx.func.signature.returns.push(AbiParam::new(int));
    
    let mut builder = FunctionBuilder::new(&mut ctx.func, builder_ctx);
    let block = builder.create_block();
    builder.append_block_params_for_function_params(block);
    builder.switch_to_block(block);
    builder.seal_block(block);
    
    let val = codegen_expr(expr, &mut builder)?;
    
    builder.ins().return_(&[val]);
    builder.finalize();
    
    // Define function in module
    let id = module.declare_function("main", cranelift_module::Linkage::Export, &ctx.func.signature)?;
    module.define_function(id, &mut ctx)?;
    module.clear_context(&mut ctx);
    module.finalize_definitions();
    
    // Get a pointer to the compiled function
    let code_ptr = module.get_finalized_function(id);
    Ok(code_ptr)
}

fn codegen_expr(expr: &Expr, builder: &mut FunctionBuilder) -> Result<Value> {
    let int = builder.func.signature.returns[0].value_type;
    match expr {
        Expr::Number(n) => Ok(builder.ins().iconst(int, *n)),
        Expr::Add(lhs, rhs) => {
            let l = codegen_expr(lhs, builder)?;
            let r = codegen_expr(rhs, builder)?;
            Ok(builder.ins().iadd(l, r))
        }
        Expr::Mul(lhs, rhs) => {
            let l = codegen_expr(lhs, builder)?;
            let r = codegen_expr(rhs, builder)?;
            Ok(builder.ins().imul(l, r))
        }
    }
}

fn main() -> Result<()> {
    // Expression: (2 + 3) * 4
    let expr = Expr::Mul(
        Box::new(Expr::Add(Box::new(Expr::Number(2)), Box::new(Expr::Number(3)))),
        Box::new(Expr::Number(4)),
    );
    
    let mut builder_ctx = FunctionBuilderContext::new();
    let mut jit_builder = JITBuilder::new(cranelift_module::default_libcall_names());
    let mut module = JITModule::new(jit_builder);
    
    let code_ptr = compile_expr(&expr, &mut builder_ctx, &mut module)?;
    
    // Cast code pointer to callable function
    let func = unsafe { std::mem::transmute::<*const u8, fn() -> i64>(code_ptr) };
    let result = func();
    
    println!("JIT result: {}", result); // Should print 20
    
    Ok(())
}
