# CHUNKS_MANIFEST · givegpt.rar · base64 分块（3 块）

**目标文件**：`givegpt.rar`，17479 字节，SHA-256 `ce4ef0eeb8b5829ed53b52cafedb0fbd477b258bdc71dd78d0456dbf956d5fcc`。
**拼法**：按 part01 → part03 顺序，把每个 `chunks/partNN.txt` 的全部文本原样（无换行、无空白）依次拼接，
得到 23308 个字符的 base64 串；`base64.b64decode(...)` 后应为 17479 字节且 sha256 一致。
每块长度是 4 的倍数，可单独解码。

| 块 | 字符数 | 文本 sha256 | 解码字节数 | 解码后 sha256 |
|---|---|---|---|---|
| `part01.txt` | 8000 | `6e1ca3f2f02a6d49445a1e92459b93a30aa7b8c36398332c157ba9d5c99e97a1` | 6000 | `6c806009e40aca706a413d63062044f98f4234f13710804218d83585643e80a4` |
| `part02.txt` | 8000 | `dc32c36dfb85b9e88cff26477498f4f2a2d0bbd10b2ead978538cfe466de31e0` | 6000 | `2063a36cbc2afeb8baded31ecb740d95f842ba6692ab0d1b8626e98e75834757` |
| `part03.txt` | 7308 | `88f86b37f389bc10c78286bde7af02b14a16a9134a65dae7ab96d42890ae43ef` | 5479 | `6c45b3386e16412d20a99c6e7a1702bab6b57ac1d43a60c75cebf1e56e45b729` |

## 机器可读清单（JSON；顺序即拼接顺序）

```json
[{"part": "part01.txt", "chars": 8000, "text_sha256": "6e1ca3f2f02a6d49445a1e92459b93a30aa7b8c36398332c157ba9d5c99e97a1", "decoded_bytes": 6000, "decoded_sha256": "6c806009e40aca706a413d63062044f98f4234f13710804218d83585643e80a4"}, {"part": "part02.txt", "chars": 8000, "text_sha256": "dc32c36dfb85b9e88cff26477498f4f2a2d0bbd10b2ead978538cfe466de31e0", "decoded_bytes": 6000, "decoded_sha256": "2063a36cbc2afeb8baded31ecb740d95f842ba6692ab0d1b8626e98e75834757"}, {"part": "part03.txt", "chars": 7308, "text_sha256": "88f86b37f389bc10c78286bde7af02b14a16a9134a65dae7ab96d42890ae43ef", "decoded_bytes": 5479, "decoded_sha256": "6c45b3386e16412d20a99c6e7a1702bab6b57ac1d43a60c75cebf1e56e45b729"}]
```

