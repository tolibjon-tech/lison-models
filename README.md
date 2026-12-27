# ovoz-models

Copies of the voice files that [Ovoz](https://github.com/tolibjon-tech/ovoz) downloads. The program asks Hugging Face first and comes here when it gets no answer. Nothing in the files was changed.

## gapiring-edge

Uzbek. Gapiring by Gapi (https://gapi.uz), an adaptation of Kyutai Pocket TTS (https://huggingface.co/kyutai/pocket-tts), CC BY 4.0. Licence text: [gapiring-edge/LICENSE](gapiring-edge/LICENSE).

From [islomov/gapi-uz-gapiring-v2](https://huggingface.co/islomov/gapi-uz-gapiring-v2/tree/6d66dbee4024c3a04b0ef7c74f035ff06251d758/edge), version `6d66dbee4024c3a04b0ef7c74f035ff06251d758`.

| File | Bytes | SHA-256 |
|---|---|---|
| `gapiring-edge/flow_lm_main_int8.onnx` | 76,290,641 | `a5af4e0e4a4126b449179737209a38140ce2fb15d2810d98f90162c439dc0d75` |
| `gapiring-edge/mimi_decoder_int8.onnx` | 22,599,552 | `7008df92f364372980819258bae820427ffb7ec6cf8c5b5f61e7be69e76a2af6` |
| `gapiring-edge/flow_lm_flow_int8.onnx` | 10,048,804 | `7baffd61cf0e6e75995756526749e09c1a751aa6b254ca031c5c677408cc4703` |
| `gapiring-edge/text_conditioner_int8.onnx` | 8,274,203 | `0e2b36275200e0ec547dd45638b08b01faad01aa8f2d0ec52214f51a76d0eda1` |
| `gapiring-edge/tokenizer.json` | 130,097 | `7f210615ab309434b398f8b0323d68215b244ecca692a81652ea0c67cd1c2b44` |
| `gapiring-edge/bundle.json` | 10,703 | `f11272898d253ddb89bb89504c4a6460e2671ee0cd3b9ef5645fe2c455f2464f` |
| `gapiring-edge/voices/f1.bin` | 266,240 | `194afc40c3242ba672fde4913fef68379db53ef2ad7a7ec6321f4cac93fc7668` |
| `gapiring-edge/voices/m1.bin` | 266,240 | `d0414c245e37d8a03d8a4a797485aad28a7b02cb88b915cdbaf42be923f7b759` |

## phonon

English. Phonon by Gradium, Apache-2.0. Licence text: [phonon/LICENSE](phonon/LICENSE).

The model is from [gradium/phonon-31m-en](https://huggingface.co/gradium/phonon-31m-en/tree/a924866d9e6e2ad91fc3c797d3ef28587f021026), version `a924866d9e6e2ad91fc3c797d3ef28587f021026`. The voices are from [gradium/phonon-voices](https://huggingface.co/gradium/phonon-voices/tree/6eb682034a8b7ddf8b0cc14664975b93f1bcb403), version `6eb682034a8b7ddf8b0cc14664975b93f1bcb403`, where they are called `vjFyp2BcCyTlUmYb.safetensors` (Everly), `d9XCyhjo4JhkHF1d.safetensors` (Miles), `gfP44RlHwr2kEwk7.safetensors` (Bryony), `YyKcxPG7iIgS3jsK.safetensors` (Hugh).

| File | Bytes | SHA-256 |
|---|---|---|
| `phonon/model.q8.gguf` | 64,512,352 | `a7d9aad2cd6dc66473f24a08bc6d2939030ef4d751ef82349361fbef3272dbae` |
| `phonon/tokenizer.json` | 277,967 | `691a00068fa7b989f2f3e5ae5daa2d1a5bb319f2d5360deafcfb19a8bb6e7936` |
| `phonon/config.json` | 4,634 | `b5d0f88353638370d94035b7d73d7d6577c0554d78f8d7ecfd40490aae39ae85` |
| `phonon/voices/everly.safetensors` | 256,136 | `958ea94da14f46dd48c7f64adac11ed2ad2aa45f7ccd165dfebab5272664402e` |
| `phonon/voices/miles.safetensors` | 256,136 | `eab20e4f159b48cfbc01b1885804e24f681f80e7a64f909182763a4e3361bee8` |
| `phonon/voices/bryony.safetensors` | 256,136 | `bcc207a73b7885e45b49ab633d3377a10158292e3a7cef9cd6764ad107f1cb9b` |
| `phonon/voices/hugh.safetensors` | 256,136 | `3169d74b47a54d1eb15e4c243f56393abe9fe90c7e1c308ecf96ee67618b152a` |
