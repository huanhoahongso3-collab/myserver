# dhpOS Minecraft Server (`noworld` branch)

*(English | [Tiếng Việt](#tiếng-việt))*

---

## English

A pre-configured **Minecraft Spigot** server (MC `26.1.2`) designed to run **directly on GitHub Actions CI** with **playit.gg** tunneling.

> **Why `noworld`?**  
> This branch has no pre-generated `world/` folder. On the first run, the server generates a fresh world and automatically commits/pushes it back to GitHub when stopped.

### 1. How to Set Up This Branch (GitHub Actions CI)

Everything runs through `.github/workflows/new.yaml` (`Minecraft Server with Local Playit`).

1. **Fork or push this repository** (branch `noworld`) to your own GitHub account.
2. **Branch in CI (`.github/workflows/new.yaml`):**
   - The workflow automatically checks out and pushes to the branch that triggered it (`${{ github.ref_name }}`, which defaults to your fork's main/default branch).
3. **Add Repository Secrets** (`Settings` → `Secrets and variables` → `Actions` → `New repository secret`):
   - `PLAYIT_SECRET`: Your tunnel secret from [playit.gg](https://playit.gg/).
   - `FINE_GRAINED_PAT`: A GitHub Fine-Grained Personal Access Token with **Contents: Read and write** on this repository (used to save and force-push the world back to GitHub).
4. **Start the Server:**
   - Go to the **Actions** tab → **Minecraft Server with Local Playit** → **Run workflow**.
   - Wait for Java 26, `playit-linux-amd64`, and `server.jar` to start.
   - Connect using your **playit.gg** public address!

*(Optional: To run locally instead of CI, export `PLAYIT_SECRET="..."`, run `chmod +x playit-linux-amd64`, and run `java -jar server.jar`.)*

### 2. Beginner's Guide: What to Do After Starting

- **Give yourself Admin (OP):** Since GitHub Actions CI has no interactive console, you cannot type `op` commands while it is running. Instead, edit `ops.json` in the repository before starting the server (add your username and UUID), for example:
  ```json
  [
    {
      "uuid": "00000000-0000-0000-0000-000000000000",
      "name": "DanVN31",
      "level": 4,
      "bypassesPlayerLimit": false
    }
  ]
  ```
- **Safe Shutdown:** Run `/stop` in-game (as OP) or cancel the workflow in GitHub Actions so the `Final Force Push` step saves your world.
- **Key `server.properties` settings:**
  - `server-port=5610`
  - `max-players=10`
  - `difficulty=easy`
  - `online-mode=false` (allows both premium and offline/cracked clients)
- **Included Plugins:**
  - **Crossplay & Versions:** `Geyser-Spigot` (Bedrock + Java), `ViaVersion`, `ViaBackwards`, `ViaRewind`
  - **Gameplay & QoL:** `AxGraves`, `DeathBack`, `SetHomePlugin`, `JustTPA`, `Veinminer`, `GSit`, `SleepVote`, `TradeCycle`, `SmartSpawner`, `Not-Too-Expensive`, `DirectionHUD`, `HoloMobHealth`, `ImageFrame`, `SkinsRestorer`
  - **Performance & Admin:** `LagFixer`, `Clumps`, `FreezeHibernate`, `LuckPerms`, `OpenInv`, `ProtocolLib`, `spark`, `TabListPing`

### 3. Let Friends Start the Server via a Website (Safe Scoped PAT)

You can build a simple static webpage (e.g., on GitHub Pages) so friends can click a button to trigger the `workflow_dispatch` event without giving them access to your GitHub account.

> **Sample Webpage Included:** See [`action.html`](./action.html) in this repository for a ready-to-use launcher page you can host on GitHub Pages or open locally.

1. **Create a Safe Fine-Grained PAT:**
   - Go to GitHub **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens**.
   - **Repository access:** Select **Only select repositories** → choose **only** your Minecraft server repo.
   - **Permissions:** Under **Repository permissions**, set **Actions** to **Read and write** (leave everything else as *No access*).
   - Because it is scoped only to `Actions` on that single repo, it cannot read/modify your other repos or account settings.
2. **Trigger the Workflow from Your Webpage (`fetch`):**
   ```javascript
   await fetch("https://api.github.com/repos/YOUR_USER/YOUR_REPO/actions/workflows/new.yaml/dispatches", {
     method: "POST",
     headers: {
       "Authorization": "Bearer YOUR_SCOPED_PAT",
       "Accept": "application/vnd.github+json"
     },
     body: JSON.stringify({ ref: "noworld" })
   });
   ```

---

## Tiếng Việt

Server **Minecraft Spigot** (MC `26.1.2`) được cấu hình sẵn để chạy **trực tiếp trên GitHub Actions CI** kết hợp với **playit.gg**.

> **Tại sao nhánh này tên là `noworld`?**  
> Thư mục `world/` được bỏ trống có chủ đích. Khi bạn chạy server lần đầu, thế giới mới sẽ tự động được tạo và tự động commit/push lưu lại lên GitHub khi tắt server.

### 1. Hướng dẫn cài đặt nhánh này (Chạy trên GitHub Actions CI)

Mọi thứ chạy thông qua file `.github/workflows/new.yaml` (`Minecraft Server with Local Playit`).

1. **Fork hoặc push repository này** (nhánh `noworld`) về tài khoản GitHub của bạn.
2. **Nhánh chạy trong CI (`.github/workflows/new.yaml`):**
   - Workflow tự động checkout và push về đúng nhánh đang kích hoạt (`${{ github.ref_name }}`, mặc định là nhánh chính của bản fork).
3. **Thêm Repository Secrets** (`Settings` → `Secrets and variables` → `Actions` → `New repository secret`):
   - `PLAYIT_SECRET`: Mã secret tunnel lấy từ [playit.gg](https://playit.gg/).
   - `FINE_GRAINED_PAT`: GitHub Fine-Grained Personal Access Token có quyền **Contents: Read and write** cho repo này (dùng để lưu và force-push world lên lại GitHub).
4. **Khởi động Server:**
   - Vào tab **Actions** → **Minecraft Server with Local Playit** → **Run workflow**.
   - Đợi Java 26, `playit-linux-amd64` và `server.jar` khởi chạy.
   - Vào game bằng địa chỉ IP/domain từ **playit.gg** của bạn!

*(Tùy chọn: Nếu muốn chạy trên máy cá nhân thay vì CI, hãy `export PLAYIT_SECRET="..."`, chạy `chmod +x playit-linux-amd64`, rồi chạy `java -jar server.jar`.)*

### 2. Hướng dẫn cho người mới: Cần làm gì sau khi mở Server?

- **Cấp quyền Admin (OP):** Vì GitHub Actions CI không có console tương tác, bạn không thể gõ lệnh `op` khi server đang chạy. Hãy thêm tên nhân vật và UUID của bạn trực tiếp vào file `ops.json` trong repo trước khi bật server, ví dụ:
  ```json
  [
    {
      "uuid": "00000000-0000-0000-0000-000000000000",
      "name": "DanVN31",
      "level": 4,
      "bypassesPlayerLimit": false
    }
  ]
  ```
- **Tắt server an toàn:** Gõ lệnh `/stop` trong game (bằng tài khoản OP) hoặc bấm Cancel workflow trên GitHub Actions để bước `Final Force Push` kịp lưu lại world lên GitHub.
- **Các cài đặt chính trong `server.properties`:**
  - `server-port=5610`
  - `max-players=10`
  - `difficulty=easy`
  - `online-mode=false` (cho phép cả tài khoản bản quyền lẫn tài khoản offline/cracked vào chơi)
- **Plugin đã cài sẵn:**
  - **Chơi chéo & Đa phiên bản:** `Geyser-Spigot` (Bedrock + Java), `ViaVersion`, `ViaBackwards`, `ViaRewind`
  - **Gameplay & Tiện ích:** `AxGraves` (rương giữ đồ khi chết), `DeathBack`, `SetHomePlugin`, `JustTPA`, `Veinminer`, `GSit`, `SleepVote`, `TradeCycle`, `SmartSpawner`, `Not-Too-Expensive`, `DirectionHUD`, `HoloMobHealth`, `ImageFrame`, `SkinsRestorer`
  - **Hiệu năng & Quản trị:** `LagFixer`, `Clumps`, `FreezeHibernate`, `LuckPerms`, `OpenInv`, `ProtocolLib`, `spark`, `TabListPing`

### 3. Tạo Website dùng PAT để bạn bè tự mở Server (An toàn)

Bạn có thể tạo một trang web tĩnh đơn giản (ví dụ trên GitHub Pages) để bạn bè bấm nút kích hoạt `workflow_dispatch` mà không cần đưa tài khoản GitHub của bạn cho họ.

> **File mẫu có sẵn:** Xem [`action.html`](./action.html) ngay trong repo này để dùng luôn hoặc đưa lên GitHub Pages.

1. **Tạo Fine-Grained PAT an toàn:**
   - Vào GitHub **Settings** → **Developer settings** → **Personal access tokens** → **Fine-grained tokens**.
   - **Repository access:** Chọn **Only select repositories** → chỉ chọn **duy nhất** repo server Minecraft của bạn.
   - **Permissions:** Ở mục **Repository permissions**, chỉ bật **Actions** thành **Read and write** (tất cả quyền khác để *No access*).
   - Vì token chỉ có quyền `Actions` trên đúng 1 repo này, người khác không thể đọc/sửa code hay đụng vào các repo khác của bạn.
2. **Gọi API kích hoạt Workflow từ Website (`fetch`):**
   ```javascript
   await fetch("https://api.github.com/repos/TEN_USER/TEN_REPO/actions/workflows/new.yaml/dispatches", {
     method: "POST",
     headers: {
       "Authorization": "Bearer PAT_CUA_BAN",
       "Accept": "application/vnd.github+json"
     },
     body: JSON.stringify({ ref: "noworld" })
   });
   ```
