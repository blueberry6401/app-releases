# App releases

Bản build của các app cá nhân. Repo này không chứa source code.

## App cần cài khi có Mac mới

| App | Dùng để làm gì | Yêu cầu máy |
|---|---|---|
| [KeyRules](#keyrules) | Đổi phím tắt, snap cửa sổ, giữ ⌘Q để thoát, ẩn icon menu bar, system monitor, dictation | macOS 15 trở lên, chip Apple hoặc Intel |
| [Clipboard](#clipboard) | Lịch sử clipboard, sync qua iCloud | macOS 15 trở lên, chip Apple hoặc Intel |
| [FinderX](#finderx) | Duyệt file thay Finder, có tab, tìm kiếm và terminal | macOS 26 trở lên, chỉ chip Apple |
| [Orca](#orca) | Bản build riêng, nằm ở repo [`blueberry6401/orca`](https://github.com/blueberry6401/orca/releases/latest) | Chỉ chip Apple |

**Không cần cài:** HoldQ, vì đã gộp vào KeyRules và ngừng phát triển.

## Cài một lượt

Dán vào Terminal, tick các app muốn cài rồi bấm Enter:

```bash
curl -fsSL https://raw.githubusercontent.com/blueberry6401/app-releases/main/setup | bash
```

Phím: ↑ ↓ để di chuyển, Space để tick, A để chọn hết, Enter để cài, Q để thoát.

App nào máy đã có thì script không đụng tới, chỉ báo có bản mới hay không.

## Cài từng app

Các lệnh và link dưới đây luôn lấy bản mới nhất. Cài xong, app tự kiểm tra bản mới.

### KeyRules

```bash
curl -fsSL https://github.com/blueberry6401/app-releases/releases/download/keyrules-latest/install | bash
```

Quyền cần cấp: Accessibility. Dictation cần thêm Microphone và API key, và Screen Recording nếu muốn nó nhìn cửa sổ.

### Clipboard

```bash
curl -fsSL https://github.com/blueberry6401/app-releases/releases/download/clipboard-latest/install | bash
```

Quyền cần cấp: Accessibility. Muốn sync thì đăng nhập cùng tài khoản iCloud.

### FinderX

```bash
curl -fsSL https://github.com/blueberry6401/app-releases/releases/download/finderx-latest/install | bash
```

Quyền cần cấp: Accessibility, chỉ khi muốn FinderX mở thay Finder (Settings ▸ Finder).

### Orca

[Tải Orca (.dmg)](https://github.com/blueberry6401/orca/releases/latest/download/orca-macos-arm64.dmg), mở ra rồi kéo Orca vào Applications. Hoặc dùng lệnh cài một lượt ở trên.
