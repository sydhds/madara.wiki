# Milestone 2 ideas

## Idea 1: Avoid Encode/Decode by using ~ dyn Enum ?

```Rust
use std::any::Any;
use std::marker::PhantomData;

#[derive(Debug, Clone)]
enum ArgumentValue {
    ValueString(String),
    ValueU64(u64),
}

impl ArgumentValueTrait for ArgumentValue {
    fn as_any(&self) -> &dyn Any {
        self
    }
}

impl Into<Box<dyn ArgumentValueTrait>> for String {
    fn into(self) -> Box<dyn ArgumentValueTrait> {
        Box::new(ArgumentValue::ValueString(self))
    }
}

impl Into<Box<dyn ArgumentValueTrait>> for u64 {
    fn into(self) -> Box<dyn ArgumentValueTrait> {
        Box::new(ArgumentValue::ValueU64(self))
    }
}


trait ArgumentValueTrait {
    fn as_any(&self) -> &dyn Any;
}

/*
impl AsArgumentValue for ArgumentValue {}
*/

trait ArgumentTrait {

    type Output: ArgumentValueTrait;

    fn foo(&self);
    fn get_value(&self) -> Box<dyn ArgumentValueTrait>;
}

struct Argument<T> {
    value: T,
    // phantom: PhantomData<U>,
}

impl<T: Clone + Into<Box<dyn ArgumentValueTrait>> + std::fmt::Debug> ArgumentTrait for Argument<T> {

    type Output = ArgumentValue;

    fn foo(&self) {
        println!("foo");
    }

    fn get_value(&self) -> Box<dyn ArgumentValueTrait> {

        // let v = self.value.as_any().downcast_ref::<T>().unwrap();
        // ArgumentValue::ValueString(self.value.clone())
        // self.value.clone()
        let v0 = self.value.clone();
        // v0.into());
        println!("v0: {:?}", v0);
        v0.into()
    }
}

impl ArgumentValueTrait for Argument<String> {
    fn as_any(&self) -> &dyn Any {
        self
    }
}
impl ArgumentValueTrait for Argument<u64> {
    fn as_any(&self) -> &dyn Any {
        self
    }
}
impl ArgumentValueTrait for Argument<u32> {
    fn as_any(&self) -> &dyn Any {
        self
    }
}


fn main0() {
    println!("Hello, world!");

    // let e1: Box<dyn ArgumentValueTrait> = Box::new(ArgumentValue::ValueString("BAR".to_string()));
    // let e1v = e1.as_any().downcast_ref::<ArgumentValue>().cloned().unwrap();
    // println!("e1v: {:?}", e1v);

    let a: Argument<String> = Argument { value: "toto".to_string()};
    a.foo();
    let v0 = a.get_value();

    let v1 = v0
        .as_any()
        .downcast_ref::<ArgumentValue>()
        .cloned()
        .unwrap();
    println!("v1: {:?}", v1);
    // let v = v1.unwrap().clone();
    // println!("v: {}", v);
}

struct ArgumentList {
    pub arguments: Vec<Box<dyn ArgumentValueTrait>>,
    // pub arguments: Vec<dyn ArgumentValueTrait>,
}

fn main() {

    let a1_ = Argument { value: "foo1".to_string() };
    let a1: Box<dyn ArgumentValueTrait> = Box::new(a1_);
    // println!("a1: {:?}", a1);

    let mut al: ArgumentList = ArgumentList {
        arguments: vec![
            Box::new(Argument { value: "foo1".to_string() }),
            Box::new(Argument { value: 100u64 }),
        ]
        // arguments: vec![
        //     Argument { value: "foo1".to_string() }.into(),
        //     Argument { value: 100u64 }.into(),
        // ]
    };

    // println!("al len: {:?}", al.arguments.len());
    al.arguments.push(Box::new(Argument { value: 42u32 } ));
}
```

* Pros
  * Replace Vec<u8> by Vec<Box<dyn ArgumentValueTrait>
* Cons 
  * Not optimal - still requires to move from stack to heap then from heap to stack

## Idea 2: Avoid using Encode/Decode with a regular Enum?

* Enum is generated in macro decl_runtime_api!
  * enum RuntimeArguments { ... }
* Then when creating the NativeElseWasmExecutor<D: NativeExecutionDispatch, AG: RuntimeArguments  

* Pros:
  * Optimal: use static dispatch
* Cons:
  * Modify a lot of struct / trait to handle genericity
  * Not sure it works with all trait bounds (Need some more testings)


