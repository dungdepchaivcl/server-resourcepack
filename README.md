# Gói tài nguyên máy chủ Minecraft

[Tải ServerPack.zip](https://raw.githubusercontent.com/dungdepchaivcl/server-resourcepack/v1.0.0/ServerPack.zip) · 9,68 MiB · Định dạng 104.0

Gói này kết hợp Làng Vuông, Cổ Vật Thất Lạc (ForgottenRelics) và BizarreSMP. Máy chủ gửi một gói duy nhất cho người chơi khi kết nối.

## Cài đặt

1. Dừng máy chủ. Trong `server.properties`, thay các dòng cùng tên bằng đoạn dưới đây. Thêm dòng nào còn thiếu.

```properties
resource-pack=https://raw.githubusercontent.com/dungdepchaivcl/server-resourcepack/v1.0.0/ServerPack.zip
resource-pack-sha1=723a47832c7f1229672649ba7d8dba34a35278de
resource-pack-id=a264592e-1690-4616-ae98-5ffbac53360d
require-resource-pack=true
```

2. Sửa các khóa hiện có trong cấu hình plugin. Giữ nguyên các mục khác và phần thụt đầu dòng của YAML.

| Tệp | Mục | Dòng cần đặt trong mục |
| --- | --- | --- |
| `plugins/BizarreSMP/config.yml` | `stand-projection:` | `use-resource-pack: true` |
| `plugins/ForgottenRelics/config.yml` | `goi-tai-nguyen:` | `che-do: tat` |
| `plugins/LangVuong/config.yml` | `goi-tai-nguyen:` | `che-do: tat` |

3. Khởi động lại máy chủ và vào game để kiểm tra. Khi được hỏi, hãy chấp nhận tải gói. Người từ chối sẽ không thể vào máy chủ.

Khi đổi sang bản mới, hãy cập nhật đường dẫn ZIP và SHA-1 cùng lúc.
