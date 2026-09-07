# docs/wiki/

Local cache của repo [interface-daodung/leetcode.wiki](https://github.com/interface-daodung/leetcode.wiki) (GitHub Wiki tách biệt).

Repo này có `.git` riêng, **không liên quan đến git của repo cha**. Mọi thao tác git (commit, push, log, diff) đều nên chạy trong thư mục này, không phải root.

## Sửa wiki

1. Mở file `.md` trong thư mục này (vd `Home.md`, `_Sidebar.md`).
2. Sửa nội dung.
3. Chạy `pnpm wiki:push` từ **root repo** — script sẽ commit + force push lên `master` của wiki repo.

## Đồng bộ ngược (pull wiki mới về local)

Mặc định script **không pull** vì policy là single-source-of-truth từ local. Nếu wiki trên GitHub có thay đổi từ nguồn khác:

```bash
cd docs/wiki
git pull --rebase origin master
```

## Format

GitHub Wiki mặc định dùng **Markdown** (`.md`). Trang `Home.asciidoc` rỗng từ lần tạo đầu đã bị xóa. Không tạo file `.asciidoc` mới — GitHub sẽ tự chuyển wiki sang AsciiDoc mode và phá layout Markdown.