# Soạn giáo án

Skill cho Claude: soạn **giáo án buổi dạy kèm** và **bộ slide thực hành** từ phiếu 7 ô giáo viên điền, phiếu khảo sát học viên, hoặc mô tả bằng lời.

## Tải về

[soan-giao-an.skill](https://github.com/vuuhaomyhang-cmd/soan-giao-an/releases/download/v1.0/soan-giao-an.skill)

## Cài đặt

**Trên Claude (web hoặc app):** mở phần Skills trong cài đặt, chọn tải skill lên và chọn file `soan-giao-an.skill`.

**Trên Claude Code:** giải nén file `.skill` (đây là file zip), chép thư mục `soan-giao-an` vào `~/.claude/skills/`.

## Cách dùng

Gửi Claude phiếu 7 ô đã điền (Người học · Nỗi đau · Kết quả · Hiểu lầm · Phương pháp · Bài toán thực hành · Điều kiện) và nói "soạn giáo án". Chưa có phiếu thì Claude sẽ gửi phiếu cho bạn điền.

Đầu ra:
1. Giáo án nội bộ: mục tiêu buổi, chân dung học viên, hiểu lầm cần sửa, kịch bản theo phút, học liệu từng bước, bài về nhà.
2. Bộ slide thực hành 10–16 slide, theo màu và font của giáo viên nếu có.

Nội dung đầy đủ của skill nằm trong [SKILL.md](SKILL.md).
