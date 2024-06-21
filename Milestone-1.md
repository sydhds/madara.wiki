# Milestone 1

## TODO

* create PR to Madara repo
* Report issue with js code (faucet js code)
* Report issue with gomu-gomu (Need more tests?)
* Report issue with custom spam tx code & initial tx

## RPC call (python trash code)

```Python
import sys
import json
import requests

def get_block_latest(url_public: str, block_hash: str):
    headers = {'Content-type': 'application/json'}
    payload = json.dumps({
        "jsonrpc": "2.0",
        "method": "starknet_getBlockWithTxHashes",
        "id": 1,
        "params": [
            "latest"
        ]
    })
    response = requests.post(url_public, data=payload, headers=headers)
    return response.json()

def get_block_pending(url_public: str):
    headers = {'Content-type': 'application/json'}
    payload = json.dumps({
        "jsonrpc": "2.0",
        "method": "starknet_getBlockWithTxHashes",
        "id": 1,
        "params": [
            "pending"
        ]
    })
    response = requests.post(url_public, data=payload, headers=headers)
    return response.json()

def get_block_by_block_number(url_public: str, block_number: int):
    headers = {'Content-type': 'application/json'}
    payload = json.dumps({
        "jsonrpc": "2.0",
        "method": "starknet_getBlockWithTxHashes",
        "id": 1,
        "params": [
            {"block_number": block_number}
        ]
    })
    response = requests.post(url_public, data=payload, headers=headers)
    return response.json()

def get_block_by_block_hash(url_public: str, hash: str):
    headers = {'Content-type': 'application/json'}
    payload = json.dumps({
        "jsonrpc": "2.0",
        "method": "starknet_getBlockWithTxHashes",
        "id": 1,
        "params": [
            {"block_hash": hash}
        ]
    })
    print("payload:")
    print(payload)
    print("===")
    response = requests.post(url_public, data=payload, headers=headers)
    return response.json()

def block_hash_and_number(url_public: str):
    headers = {'Content-type': 'application/json'}
    payload = json.dumps({
        "jsonrpc": "2.0",
        "method": "starknet_blockNumber",
        "id": 1,
        "params": [
        ]
    })
    response = requests.post(url_public, data=payload, headers=headers)
    return response.json()

def spam_tx(url_public: str):
    headers = {'Content-type': 'application/json'}
    payload = json.dumps({
        "jsonrpc": "2.0",
        "method": "starknet_",
        "id": 1,
        "params": [
        ]
    })




if __name__ == "__main__":

    url_pub = "http://localhost:9944"
    # print("block hash: {sys.argv[1]}")
    # print(get_block_by_block_hash(url_pub, sys.argv[1]))
    print(get_block_pending(url_pub))

    if 0:
        res = block_hash_and_number(url_pub)
        print("block number:", res["result"])
        res2 = get_block_by_block_number(url_pub, res["result"])
        print("block:", res2)
```

## Spam tx to Madara (trash code)

```
// use std::intrinsics::mir::Field;
use starknet_accounts::Account;
use starknet_contract::ContractFactory;
use starknet_test_utils::MadaraClient;
use starknet_test_utils::utils::{AccountActions, build_deploy_account_tx, build_oz_account_factory, build_single_owner_account, read_erc20_balance};
use starknet_core::types::{BlockId, BlockTag, BroadcastedInvokeTransaction, BroadcastedInvokeTransactionV1, BroadcastedTransaction, FieldElement, FunctionCall, MaybePendingTransactionReceipt, MsgToL1, TransactionReceipt, TransactionTrace};
use starknet_core::utils::get_selector_from_name;
use starknet_rpc_test::{SendTransactionError, Transaction};

use url::Url;
use starknet_rpc_test::constants::{ACCOUNT_CONTRACT_ADDRESS, ARGENT_CONTRACT_ADDRESS, MULTIPLY_TEST_CONTRACT_ADDRESS, SIGNER_PRIVATE};
use starknet_test_utils::fixtures::{madara, ThreadSafeMadaraClient};
use starknet_providers::Provider;
use starknet_rpc_test::utils::{get_contract_address_from_deploy_tx, U256};
use starknet_test_utils::constants::MAX_FEE_OVERRIDE;

#[tokio::main]
async fn main() {

    let url = Url::parse("http://localhost:9944").expect("Cannot build rpc url");
    let mut client = MadaraClient::new(url);

    // let res = client.health().await;
    // println!("res: {:?}", res);

    let rpc = client.get_starknet_client();

    // Contract test
    // src code: configs/genesis-assets/test.json
    // address & class: docs/genesis.md
    let contract_address = FieldElement::from_hex_be("0x1111").unwrap();

    /*
    let without_arg = || async {
        rpc.call(
            FunctionCall {
                contract_address,
                entry_point_selector: get_selector_from_name("without_arg").unwrap(),
                calldata: vec![],
            },
            BlockId::Tag(BlockTag::Latest),
        ).await.unwrap()
    };

    let without_arg_res = without_arg().await;
    println!("without_arg_res: {:?}", without_arg_res);

    let return_result = || async {
        rpc.call(
            FunctionCall {
                contract_address,
                entry_point_selector: get_selector_from_name("return_result").unwrap(),
                calldata: vec![
                    FieldElement::from_dec_str("42").unwrap()
                ],
            },
            BlockId::Tag(BlockTag::Latest),
        )
            .await
            .unwrap()
    };

    let return_result = return_result().await;
    println!("return_result: {:?}", return_result);
    println!("42: {:x}", 42);
    assert_eq!(return_result[0], FieldElement::from_dec_str("42").unwrap());

    let sqrt = || async {
        rpc.call(
            FunctionCall {
                contract_address,
                entry_point_selector: get_selector_from_name("sqrt").unwrap(),
                calldata: vec![
                    FieldElement::from_dec_str("81").unwrap()
                ],
            },
            BlockId::Tag(BlockTag::Latest),
        )
            .await
            .unwrap()
    };

    let sqrt_result = sqrt().await;
    println!("sqrt_result: {:?}", sqrt_result);


    let storage_read_write = || async {
        rpc.call(
            FunctionCall {
                contract_address,
                entry_point_selector: get_selector_from_name("test_storage_read_write").unwrap(),
                calldata: vec![
                   FieldElement::from_hex_be("0").unwrap(), // address
                   FieldElement::from_hex_be("42").unwrap() // value
                ],
            },
            BlockId::Tag(BlockTag::Latest),
        )
            .await
            .unwrap()
    };

    let storage_read_write_result = storage_read_write().await;
    println!("storage_read_write_result: {:?}", storage_read_write_result);
    */

    // Submit a transaction

    /*
    let sender_address = FieldElement::from_hex_be(ACCOUNT_CONTRACT_ADDRESS).unwrap();
    // let sender_address = FieldElement::from_hex_be(ARGENT_CONTRACT_ADDRESS).unwrap();
    let nonce = rpc.get_nonce(BlockId::Tag(BlockTag::Latest), sender_address).await.unwrap();
    let tx = BroadcastedInvokeTransactionV1 {
        max_fee: FieldElement::from_hex_be("0xfffffffffff").unwrap(),
        signature: vec![],
        nonce,
        sender_address,
        // calldata: vec![
        //     FieldElement::from_hex_be(MULTIPLY_TEST_CONTRACT_ADDRESS).unwrap(),
        //     get_selector_from_name("multiply").unwrap(),
        //     FieldElement::TWO,
        //     FieldElement::from_hex_be("2").unwrap(),
        //     FieldElement::from_hex_be("5").unwrap(),
        // ],
        calldata: vec![
            contract_address,
            get_selector_from_name("test_storage_read_write").unwrap(),
            FieldElement::from_hex_be("0").unwrap(), // address
            FieldElement::from_hex_be("42").unwrap() // value
        ],
        is_query: true,
    };

    // let invoke_transaction = BroadcastedTransaction::Invoke(BroadcastedInvokeTransaction::V1(tx.clone()));
    // let executed_tx_1 = rpc.add_invoke_transaction(invoke_transaction).await.unwrap();
    let invoke_transaction = BroadcastedInvokeTransaction::V1(tx.clone());
    let executed_tx_1 = rpc.add_invoke_transaction(invoke_transaction).await.unwrap();
    */

    let sender_address = FieldElement::from_hex_be(ACCOUNT_CONTRACT_ADDRESS).unwrap();
    let nonce = rpc.get_nonce(BlockId::Tag(BlockTag::Latest), sender_address).await.unwrap();
    println!("nonce: {}", nonce);

    let mut tx1 = BroadcastedInvokeTransactionV1 {
        max_fee: FieldElement::from_hex_be("0xfffffffffff").unwrap(),
        signature: vec![],
        nonce,
        sender_address,
        calldata: vec![
            contract_address,
            get_selector_from_name("without_arg").unwrap(),
            // FieldElement::TWO,
            // FieldElement::from_hex_be("42").unwrap(),
        ],
        // calldata: vec![
        //     contract_address,
        //     get_selector_from_name("test_storage_read_write").unwrap(),
        //     FieldElement::from_hex_be("0").unwrap(), // address
        //     FieldElement::from_hex_be("42").unwrap() // value
        // ],
        is_query: true,
    };
    let mut tx2 = BroadcastedInvokeTransactionV1 {
        max_fee: FieldElement::from_hex_be("0xfffffffffff").unwrap(),
        signature: vec![],
        nonce,
        sender_address,
        calldata: vec![
            FieldElement::from_hex_be(MULTIPLY_TEST_CONTRACT_ADDRESS).unwrap(),
            get_selector_from_name("multiply").unwrap(),
            FieldElement::TWO,
            FieldElement::from_hex_be("2").unwrap(),
            FieldElement::from_hex_be("5").unwrap(),
        ],
        // calldata: vec![
        //     contract_address,
        //     get_selector_from_name("test_storage_read_write").unwrap(),
        //     FieldElement::from_hex_be("0").unwrap(), // address
        //     FieldElement::from_hex_be("42").unwrap() // value
        // ],
        is_query: false,
    };
    
    /*
    // let invoke_transaction = BroadcastedTransaction::Invoke(BroadcastedInvokeTransaction::V1(tx.clone()));
    // let executed_tx_1 = rpc.add_invoke_transaction(invoke_transaction).await.unwrap();
    // let invoke_transaction_1 = BroadcastedInvokeTransaction::V1(tx1.clone());
    let invoke_transaction_2 = BroadcastedInvokeTransaction::V1(tx2.clone());
    // let executed_tx_1 = rpc.add_invoke_transaction(invoke_transaction_1).await.unwrap();
    let executed_tx_2 = rpc.add_invoke_transaction(invoke_transaction_2).await.unwrap();
    // println!("executed_tx_1: {:?}", executed_tx_1);
    println!("executed_tx_2: {:?}", executed_tx_2);
    */
    
    let mut i = 5000;
    while i > 0 {
        // println!("tx2 nonce: {}", tx2.nonce);
        let invoke_transaction_2 = BroadcastedInvokeTransaction::V1(tx2.clone());
        let executed_tx_2 = rpc.add_invoke_transaction(invoke_transaction_2).await.unwrap();
        // println!("executed_tx_2: {:?}", executed_tx_2);
        tx2.nonce += FieldElement::ONE;
        i -= 1;
    }

    println!("Submitting done...");
}
```