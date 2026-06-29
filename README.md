# base333333333333g
0x2Fa54408f14C05d074463cFcBb4023A014D460b1
import time
from collections import defaultdict
from web3 import Web3

RPC_URL = "https://mainnet.base.org"

TRANSFER_TOPIC = Web3.keccak(
    text="Transfer(address,address,uint256)"
).hex()

WINDOW_BLOCKS = 20
SEEDER_THRESHOLD = 5

ZERO = "0x0000000000000000000000000000000000000000"


def decode_address(topic):
    return "0x" + topic.hex()[-40:]


def main():

    w3 = Web3(Web3.HTTPProvider(RPC_URL))

    if not w3.is_connected():
        raise RuntimeError("Cannot connect")

    print("Connected to Base")
    print("Detecting wallet seeders...\n")

    last_block = w3.eth.block_number

    first_sender = {}
    seeded_wallets = defaultdict(set)

    while True:

        try:

            current_block = w3.eth.block_number

            if current_block >= last_block + WINDOW_BLOCKS:

                logs = w3.eth.get_logs({
                    "fromBlock": current_block - WINDOW_BLOCKS,
                    "toBlock": current_block,
                    "topics": [TRANSFER_TOPIC]
                })

                for log in logs:

                    sender = decode_address(log["topics"][1])
                    receiver = decode_address(log["topics"][2])

                    if sender == ZERO or receiver == ZERO:
                        continue

                    if receiver not in first_sender:

                        first_sender[receiver] = sender
                        seeded_wallets[sender].add(receiver)

                print(
                    f"\nBlocks "
                    f"{current_block - WINDOW_BLOCKS}"
                    f" -> {current_block}"
                )

                for wallet, children in seeded_wallets.items():

                    if len(children) >= SEEDER_THRESHOLD:

                        print("🌱 Wallet Seeder")
                        print("Seeder:", wallet)
                        print("First-funded wallets:", len(children))

                        for child in list(children)[:5]:
                            print("  ", child)

                        if len(children) > 5:
                            print("  ...")

                        print()

                last_block = current_block

            time.sleep(3)

        except Exception as e:

            print("Error:", e)
            time.sleep(5)


if __name__ == "__main__":
    main()
