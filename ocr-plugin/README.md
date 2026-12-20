# TaskWin Tools 글자 추출 플러그인 (OCR plugin)

TaskWin Tools의 '글자 추출' 기능이 쓰는 파일 묶음입니다.
**이 폴더의 파일은 TaskWin Tools 제작자가 만든 것이 아닙니다.** 아래 원 제작자의 공개 배포본을 고치지 않고 그대로 두었습니다.
TaskWin Tools는 설치할 때 먼저 원 제작처에서 받고, 받지 못하거나 원본이 바뀌었으면(해시가 다르면) 이 사본에서 받습니다.

These files are not made by the TaskWin Tools author. They are unmodified copies of the original public releases listed below, kept as a fallback mirror.

| 파일 | 원 제작자 | 원본 | 라이선스 |
|---|---|---|---|
| `det.onnx` | PaddlePaddle (PaddleOCR) | [PaddlePaddle/PP-OCRv5_mobile_det_onnx](https://huggingface.co/PaddlePaddle/PP-OCRv5_mobile_det_onnx) `inference.onnx` | Apache-2.0 (`LICENSE-PaddleOCR.txt`) |
| `rec.onnx` | PaddlePaddle (PaddleOCR) | [PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx](https://huggingface.co/PaddlePaddle/korean_PP-OCRv5_mobile_rec_onnx) `inference.onnx` | Apache-2.0 (`LICENSE-PaddleOCR.txt`) |
| `dict.txt` | PaddlePaddle (PaddleOCR) | 위 `korean_PP-OCRv5_mobile_rec_onnx`의 `inference.yml` `character_dict` 목록을 한 줄에 한 글자로 옮김 | Apache-2.0 (`LICENSE-PaddleOCR.txt`) |
| `onnxruntime.dll` | Microsoft (ONNX Runtime) | [microsoft/onnxruntime v1.31.0](https://github.com/microsoft/onnxruntime/releases/tag/v1.31.0) `onnxruntime-win-x64-1.31.0.zip`의 `lib/onnxruntime.dll` | MIT (`LICENSE-onnxruntime.txt`, `ThirdPartyNotices-onnxruntime.txt`) |

## SHA-256

| 파일 | SHA-256 |
|---|---|
| `det.onnx` | `a431985659dc921974177a95adcfbb90fd9e51989a5e04d70d0b75f597b6e61d` |
| `rec.onnx` | `92f0b7785e64fc9090106a241cf4c1eb97472824558272751b88a2a4476d3a08` |
| `dict.txt` (줄 끝 LF) | `a88071c68c01707489baa79ebe0405b7beb5cca229f4fc94cc3ef992328802d7` |
| `onnxruntime.dll` | `0c42dc4e278f0968fdf9ebf1b1e54a74c657a9942e70803e453c91993451cf4c` |
