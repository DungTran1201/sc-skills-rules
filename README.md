<p align="center">
  <img src="assets/sc-icon.svg" alt="SC Skills & Rules Icon" width="144" />
</p>

<h1 align="center">sc-skills-rules</h1>

<p align="center">
  <strong>Khung chuẩn hóa <code>.agents</code>, <code>AGENTS.md</code> và hệ thống Skill Map cho Agent sinh &amp; kiểm tra kịch bản Teleop (OpenArm / OpenYam — Paired-data 3.0)</strong>
</p>

---

## 🧭 Giới thiệu

**`sc-skills-rules`** là kho lưu trữ trung tâm để tổ chức **Skills**, **Rules**, **Agents** và **Tools** dành cho AI Agent chuyên xây dựng kịch bản (*Scenario Builder*).

Dựa trên nền tảng hiện có trong dự án (skill chuyên biệt `sc-teleop-scenario-builder` cho quy trình **Paired-data 3.0** trên robot hai tay **OpenArm / OpenYam**), repository này thiết lập bộ khung chuẩn **`.agents/`** cùng tệp điều hướng **`AGENTS.md`** và **Skill Map** rõ ràng để bất kỳ Agent nào khi vào workspace đều nắm được cấu trúc, ranh giới nghiệp vụ và cách kích hoạt đúng skill.

### ✨ Ý nghĩa Icon độc quyền (`assets/sc-icon.svg`)

Biểu tượng độc quyền của **`sc-skills-rules`** được thiết kế riêng theo tinh thần của dự án:
- **Hai cánh tay robot đối xứng (Xanh lam & Chàm):** Đại diện cho hệ thống **Teleop hai tay (OpenArm / OpenYam)** và cặp dữ liệu **Reference ↔ Follower**.
- **Lõi kim cương hổ phách ở trung tâm:** Tượng trưng cho **Scenario Bundle** (Start scene, Tasks, Mimic / Role / Condition Followers).
- **Vòng quỹ đạo & thanh nền bên dưới:** Đại diện cho bộ khung **`AGENTS.md`** và hệ thống **`.agents`** giữ kỷ luật, cấu trúc và định tuyến cho Agent.

---

## 🗂️ Cấu trúc dự án

Hiện tại dự án chỉ thiết lập **khung thư mục `.agents/`** và **`AGENTS.md`** (chưa bổ sung thêm rules, agent profiles hay công cụ phụ trợ mới):

```text
sc-skills-rules/
├── AGENTS.md                              # Quy tắc gốc & Skill Map định tuyến cho Agent
├── README.md                              # Tài liệu giới thiệu dự án
├── assets/
│   └── sc-icon.svg                        # Icon độc quyền của sc-skills-rules
└── .agents/
    ├── skills/                            # Thư mục chứa các Skill chuyên biệt
    │   └── sc-teleop-scenario-builder/
    │       └── SKILL.md                   # Skill sinh & kiểm tra Teleop Paired-data 3.0 Bundles
    ├── rules/                             # Placeholder cho Rules miền nghiệp vụ (chưa tạo file)
    ├── agents/                            # Placeholder cho cấu hình Agent chuyên trách (chưa tạo file)
    └── tools/                             # Placeholder cho scripts / công cụ hỗ trợ (chưa tạo file)
```

---

## 🗺️ Skill Map

Agent sử dụng bảng **Skill Map** dưới đây (và trong [`AGENTS.md`](AGENTS.md)) để định tuyến yêu cầu theo cơ chế *progressive disclosure* — chỉ nạp chi tiết `SKILL.md` khi đúng phạm vi:

| Skill | Đường dẫn | Phạm vi kích hoạt | Không dùng cho (Ranh giới) | Trạng thái |
|---|---|---|---|---|
| **`sc-teleop-scenario-builder`** | [`.agents/skills/sc-teleop-scenario-builder/SKILL.md`](.agents/skills/sc-teleop-scenario-builder/SKILL.md) | Thiết kế hoặc kiểm tra **Teleop paired-data Bundles** cho OpenArm / OpenYam (Paired-data 3.0): thiết lập *Start scene*, viết *Tasks* kèm tiêu chí thành công (`High-level`, `Ends when`, `Ambiguity`, `Expected steps`), lên kế hoạch `Mimic` / `Role` / `Condition` Followers, kiểm tra quy tắc Prop/Size/Stock và bước thao tác Praxis / Scenario Manager. | HRI templates, base scenarios, interaction scenarios, personas, lời thoại nhân vật, mã lỗi HRI hoặc các lệnh HRI (`Wait for the human's command`, `Retract both arms`). | Đang hoạt động (`v0.3`) |

---

## ⚙️ Cách Agent hoạt động với khung này

1. **Đọc `AGENTS.md` trước tiên:** Agent tự động nạp [`AGENTS.md`](AGENTS.md) ở thư mục gốc để nắm kiến trúc `.agents/`, quy tắc leo thang xung đột (*escalate conflicts*) và bảng **Skill Map**.
2. **Định tuyến qua Skill Map:** Khi nhận yêu cầu liên quan tới kịch bản Teleop Paired-data 3.0, Agent đối chiếu Skill Map và đọc đầy đủ [`SKILL.md`](.agents/skills/sc-teleop-scenario-builder/SKILL.md).
3. **Tuân thủ nguyên tắc an toàn dữ liệu:** Không tự bịa ID (`TaskBox`, `Bundle`, `Task`, `SID`, `Object ID`), không tự đặt quota, đánh dấu phần chưa chắc chắn bằng `<notsure>...</notsure>` và giữ tách biệt hoàn toàn với nhánh HRI.

---

## 📌 Trạng thái hiện tại

- [x] Khởi tạo skill **`sc-teleop-scenario-builder`** (`v0.3`)
- [x] Thiết lập cấu trúc khung **`.agents/`** (`skills/`, `rules/`, `agents/`, `tools/`)
- [x] Thiết lập **`AGENTS.md`** kèm **Skill Map** và nguyên tắc vận hành
- [x] Thiết kế icon độc quyền & **`README.md`** giới thiệu
- [ ] Bổ sung các module `rules/`, `agents/`, `tools/` ở các giai đoạn tiếp theo