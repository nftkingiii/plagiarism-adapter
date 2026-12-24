# Plagiarism adapter

An evaluation adapter for Telegraph's `PLAGIARISM_DETECTION` family. It is a small LoRA package that sits on
Telegraph's foundation model and helps it tell a correct plagiarism answer from a wrong one.

## File

`PLAGIARISM_DETECTION-v7.safetensors`

| | |
|---|---|
| Format | `lora-v2`, class `judgment` |
| Size | 3,162,928 bytes |
| sha256 | `c1953be8c46b129dc9f3c6acae0bd7c022b324d71fd26d246997d08dab660c76` |
| keccak256 | `0xe1c134369420f3a37b7b40ed75efd82f375d718fd28306192479ada0d4939490` |
| Rank, alpha | 8, 16 |
| Targets | `attn.query`, `attn.value` |
| Longest input | 512 tokens |
| Foundation | `ec915083f2861de46875bfafee1a9c93070d81d71a91cb22689a4adb4705b726` |
| Tokenizer | `8bfb874b90f3b3ea9481289bf351eef77462f0935f526ea107f53789708cc5d4` |

## Local results

Each pair has one better and one worse answer. The score is how many pairs are put in the right order.

| Held-out set | Pairs | Foundation | With adapter |
|---|---|---|---|
| New items | 400 | 293 | 383 |
| New layouts and wording | 400 | 316 | 374 |
| Unseen source | 400 | 297 | 381 |
| Unseen source and layout | 300 | 240 | 282 |
| No reference answer | 300 | 172 | 213 |

These pairs are synthetic and come from our own generator. They are not Telegraph's evaluation, and results on
Telegraph's hidden pairs may be lower.

## Training data

No miner output and no evaluation pool row was used for training.

- Wikipedia lead paragraphs, by Wikipedia contributors, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
  Passages were shortened, edited and combined to make the training pairs.
- [PAWS-Wiki](https://github.com/google-research-datasets/paws) labelled paraphrase pairs, by Google.
- Project Gutenberg texts, for testing only.

The MIT licence covers this repository's own files. The source texts keep their own terms, and Telegraph's
foundation model is not included here.
