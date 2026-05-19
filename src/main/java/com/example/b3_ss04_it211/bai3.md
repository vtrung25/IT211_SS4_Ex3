| Tiêu chí        | `@PathVariable`               | `@RequestParam`                 |
| --------------- | ----------------------------- | ------------------------------- |
| Vị trí trên URL | Nằm trong path URL            | Nằm sau dấu `?`                 |
| Mục đích        | Định danh tài nguyên cụ thể   | Lọc, tìm kiếm, phân trang       |
| RESTful         | Dùng cho resource cụ thể      | Dùng cho query/filter           |
| Ví dụ           | `/movies/M001`                | `/movies?genre=Sci-Fi`          |
| Ý nghĩa         | Truy cập trực tiếp tài nguyên | Truy vấn dữ liệu theo điều kiện |

# Giải thích `@PathVariable` và `@RequestParam`

## `@PathVariable`
Dùng để lấy định danh của tài nguyên cụ thể trên URL.

Ví dụ:

```http
GET /api/v1/movies/M001
```

`M001` là ID của phim nên dùng:

```java
@PathVariable
```

---

## `@RequestParam`
Dùng cho lọc hoặc tìm kiếm dữ liệu.

Ví dụ:

```http
GET /api/v1/movies?genre=Sci-Fi
```

`genre` là điều kiện lọc nên dùng:

```java
@RequestParam
```

---

## Kết luận

- `@PathVariable` → định danh tài nguyên.
- `@RequestParam` → lọc/tìm kiếm dữ liệu.