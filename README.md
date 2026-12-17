# VERAZI: plugin bố trí đèn cho Claude

Skill `verazi-bo-tri-den`: làm bản bố trí đèn (mặt bằng chiếu sáng, DXF/PDF, bảng số lượng dán vào CRM) cho khách VERAZI theo quy chuẩn chiếu sáng đã duyệt. Nội dung skill: [skills/verazi-bo-tri-den/SKILL.md](skills/verazi-bo-tri-den/SKILL.md).

## Cài đặt

### Claude Code (CLI hoặc tab Code trong app)

```
/plugin marketplace add tavanviet1995-cmyk/verazi-bo-tri-den
/plugin install verazi-bo-tri-den@verazi
```

Cập nhật bản mới: `/plugin marketplace update verazi`.

### App Claude / claude.ai

- **Cách 1 (thêm marketplace):** Customize → Plugins → thêm marketplace từ GitHub, dán `tavanviet1995-cmyk/verazi-bo-tri-den`, rồi cài `verazi-bo-tri-den`. Quản trị viên của tổ chức có thể thêm một lần cho cả công ty.
- **Cách 2 (upload):** bấm **Code → Download ZIP** trên trang này, rồi vào Customize → Plugins → **Upload plugin** và chọn file zip.

## Cập nhật quy chuẩn

Sửa `skills/verazi-bo-tri-den/SKILL.md`, tăng `version` trong `.claude-plugin/plugin.json` và `.claude-plugin/marketplace.json`, rồi commit và push.
