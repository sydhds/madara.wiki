# Milestone 2

# 

## Code exploration

### crates/pallets/starknet/runtime_api/src/lib.rs

macro: sp_api::decl_runtime_apis!
line: 30

Thanks to cargo expand (cd crates/pallets/starknet/runtime_api && cargo expand) ->

Generate a Trait like: 

```Rust
pub trait StarknetRuntimeApiV1<Block: sp_api::BlockT> { 
    /// Returns the nonce associated with the given address in the given block
    fn nonce(contract_address: ContractAddress) -> Nonce;
    [...]
}

[...]

pub trait StarknetRuntimeApi<Block: sp_api::BlockT>: sp_api::Core<Block> {
    /// Returns the nonce associated with the given address in the given block
    fn nonce(...) -> [...] {

        let __runtime_api_impl_params_encoded__ = sp_api::Encode::encode( &( & contract_address));

        < Self as StarknetRuntimeApi< _, > >::__runtime_api_internal_call_api_at( self,
            __runtime_api_at_param__,
            __runtime_api_impl_params_encoded__,
            & ( | _version | { "StarknetRuntimeApi_nonce" }),
        )...
    }
    
    [...]
    
    fn __runtime_api_internal_call_api_at(
        &self,
        at: <Block as sp_api::BlockT>::Hash,
        params: std::vec::Vec<u8>,
        fn_name: &dyn Fn(sp_api::RuntimeVersion) -> &'static str,
    ) -> std::result::Result<std::vec::Vec<u8>, sp_api::ApiError>;
}
```

Note: parameter contract_address is encoded to a Vec<u8>

So the macro only create traits, so where is implemented the __runtime_api_internal_call_api_at?

### crates/runtime/src/lib.rs

macro: impl_runtime_apis!
line: 119

Thanks to cargo expand, the generated code is:

```Rust
impl<
        __SrApiBlock__: sp_api::BlockT + std::panic::UnwindSafe + std::panic::RefUnwindSafe,
        RuntimeApiImplCall: sp_api::CallApiAt<__SrApiBlock__> + 'static,
    > pallet_starknet_runtime_api::StarknetRuntimeApi<__SrApiBlock__>
    for RuntimeApiImpl<__SrApiBlock__, RuntimeApiImplCall>
where [...] {
    fn __runtime_api_internal_call_api_at(
        &self,
        at: <__SrApiBlock__ as sp_api::BlockT>::Hash,
        params: std::vec::Vec<u8>,
        fn_name: &dyn Fn(sp_api::RuntimeVersion) -> &'static str,
    ) -> std::result::Result<std::vec::Vec<u8>, sp_api::ApiError> {
        [...]
        let params = sp_api::CallApiAtParams {
            at,
            function: (*fn_name)(version),
            arguments: params,
            overlayed_changes: &self.changes,
            call_context: self.call_context,
            recorder: &self.recorder,
            extensions: &self.extensions,
            };
        sp_api::CallApiAt::<__SrApiBlock__>::call_api_at(self.call, params)
        [...]
    }
}
```

### sp-api

path: substrate/primitives/api/src/lib.rs
line: 646

```Rust
/// Something that can call into the an api at a given block.
#[cfg(feature = "std")]
pub trait CallApiAt<Block: BlockT> {
    /// The state backend that is used to store the block states.
    type StateBackend: StateBackend<HashingFor<Block>> + AsTrieBackend<HashingFor<Block>>;

    /// Calls the given api function with the given encoded arguments at the given block and returns
    /// the encoded result.
    fn call_api_at(&self, params: CallApiAtParams<Block>) -> Result<Vec<u8>, ApiError>;
    [...]
}
```

Note: CallApiParamas is defined in substrate/primitives/api/src/lib.rs - line 627 - arguments field type: Vec<u8>

### sc-service

path: substrate/client/service/src/client/client.rs
line: 1709

```Rust
impl<B, E, Block, RA> CallApiAt<Block> for Client<B, E, Block, RA>
where
	B: backend::Backend<Block>,
	E: CallExecutor<Block, Backend = B> + Send + Sync,
	Block: BlockT,
	RA: Send + Sync,
{
    type StateBackend = B::State;

    fn call_api_at(&self, params: CallApiAtParams<Block>) -> Result<Vec<u8>, sp_api::ApiError> {
        self.executor
            .contextual_call(
                params.at,
                params.function,
                &params.arguments,
                params.overlayed_changes,
                params.recorder,
                params.call_context,
                params.extensions,
            )
            .map_err(Into::into)
    }
    [...]
}
```

1. Note: Client == Substrate client - defined line 97
1. Note: self.executor -> impl CallExecutor<Block, Backend = B> + Send + Sync

Question: Which struct implements CallExecutor trait (defined in substrate/client/api/src/call_executor.rs - line 44) ?

path: substrate/client/service/src/client/call_executor.rs
line: 148 (or 197 for: fn contextural_call)

```Rust
impl<B, E, Block> CallExecutor<Block> for LocalCallExecutor<Block, B, E>
where
	B: backend::Backend<Block>,
	E: CodeExecutor + RuntimeVersionOf + Clone + 'static,
	Block: BlockT,
{
    type Error = E::Error;

    type Backend = B;
    [...]
    fn contextual_call(
        &self,
        at_hash: Block::Hash,
        method: &str,
        call_data: &[u8],
        changes: &RefCell<OverlayedChanges<HashingFor<Block>>>,
        recorder: &Option<ProofRecorder<Block>>,
        call_context: CallContext,
        extensions: &RefCell<Extensions>,
    ) -> Result<Vec<u8>, sp_blockchain::Error> {
        [...]
        let mut state_machine = StateMachine::new(
            &backend,
            changes,
            &self.executor,
            method,
            call_data,
            &mut extensions,
            &runtime_code,
            call_context,
        )
            .set_parent_hash(at_hash);
        state_machine.execute()
    }
}
```

### sp-state-machine

path: substrate/primitives/state-machine/src/lib.rs
line: 272

```Rust
	impl<'a, B, H, Exec> StateMachine<'a, B, H, Exec>
	where
		H: Hasher,
		H::Out: Ord + 'static + codec::Codec,
		Exec: CodeExecutor + Clone + 'static,
		B: Backend<H>,
{
    [...]
    /// Execute a call using the given state backend, overlayed changes, and call executor.
    ///
    /// On an error, no prospective changes are written to the overlay.
    ///
    /// Note: changes to code will be in place if this call is made again. For running partial
    /// blocks (e.g. a transaction at a time), ensure a different method is used.
    ///
    /// Returns the SCALE encoded result of the executed function.
    pub fn execute(&mut self) -> Result<Vec<u8>, Box<dyn Error>> {
        [...]
        let result = self
            .exec
            .call(&mut ext, self.runtime_code, self.method, self.call_data, false, self.context)
            .0;
        [...]
    }
}
```

1. Note: StateMachine call_data field type: &'a [u8]
1. Note: self.exec -> impl CodeExecutor (defined in substrate/primitives/core/src/traits.rs - line 40)
1. Question: Which struct impl CodeExecutor -> NativeElseWasmExecutor
1. Note2: NativeElseWasmExecutor defined in substrate/client/executor/src/executor.rs - line 562

### Madara

path: crates/node/src/service.rs 
line: 108

```Rust
let executor = sc_service::new_native_or_wasm_executor(config); // executor type: NativeElseWasmExecutor<ExecutorDispatch>
```

ExecutorDispatch is created like (same file - line 62):

```Rust
pub struct ExecutorDispatch;

[...]

impl sc_executor::NativeExecutionDispatch for ExecutorDispatch {
    /// Only enable the benchmarking host functions when we actually want to benchmark.
    #[cfg(feature = "runtime-benchmarks")]
    type ExtendHostFunctions = frame_benchmarking::benchmarking::HostFunctions;
    /// Otherwise we only use the default Substrate host functions.
    #[cfg(not(feature = "runtime-benchmarks"))]
    type ExtendHostFunctions = ();

    fn dispatch(method: &str, data: &[u8]) -> Option<Vec<u8>> {
        madara_runtime::api::dispatch(method, data)
    }

    fn native_version() -> sc_executor::NativeVersion {
        madara_runtime::native_version()
    }
}
```

Note: dispatch is calling: madara_runtime::api::dispatch which is defined in...

### crates/runtime/src/lib.rs

macro: impl_runtime_apis!
cargo expand:

```Rust
impl InternalImplRuntimeApis for Runtime {}
pub mod api {
    use super::*;
    pub fn dispatch(method: &str, mut _sp_api_input_data_: &[u8]) -> Option<Vec<u8>> {
        match method {
            [...]
            "StarknetRuntimeApi_nonce" => Some(sp_api::Encode::encode(&{
                let address: ContractAddress =
                    match sp_api::DecodeLimit::decode_all_with_depth_limit(
                        sp_api::MAX_EXTRINSIC_DEPTH,
                        &mut _sp_api_input_data_,
                    ) {
                        Ok(res) => res,
                        Err(e) => {
                            ::core::panicking::panic_fmt(format_args!(
                                "Bad input data provided to {0}: {1}",
                                "nonce", e
                            ));
                        }
                    };
                # [allow (deprecated)] < Runtime as pallet_starknet_runtime_api :: runtime_decl_for_starknet_runtime_api :: StarknetRuntimeApi < Block > > :: nonce (address)
            })),
        }
    }
```

Note: this call the original code in

path: crates/runtime/src/lib.rs
line: 254 

```Rust
    impl pallet_starknet_runtime_api::StarknetRuntimeApi<Block> for Runtime {
        [...]

        fn nonce(address: ContractAddress) -> Nonce {
            Starknet::nonce(address)
        }
    }
```


