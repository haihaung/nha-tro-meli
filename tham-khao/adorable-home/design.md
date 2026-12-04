---
version: anydesign-1
name: Adorable Home
source: https://apps.apple.com/us/app/adorable-home/id1486637414
captured_at: 2026-12-04
description: |
  Nhật ký đời thường vẽ tay: nét mực đen dày, màu phẳng dịu như màu nước pha sữa,
  giấy kem ấm làm nền. Giao diện như đồ gỗ và giấy dán trong nhà, để cảnh nhà và mèo là nhân vật chính.
colors:
  ink: "#30312E"
  ink-deep: "#040404"
  paper: "#FAF7EE"
  card: "#F5ECC6"
  card-edge: "#ECE4DC"
  wood-light: "#DEC67A"
  wood-label: "#B99671"
  wood-dark: "#A4643C"
  coral: "#EE754D"
  coral-bright: "#F97C54"
  sky-icon: "#B2E4EC"
  white: "#FFFEFB"
  floor: "#D4C49C"
  grass: "#ACC464"
  grass-dark: "#74A454"
  pool: "#6CDCFC"
  accent-orange: "#FCA42C"
typography:
  title: { fontFamily: "hand-drawn rounded monospace, e.g. 'Mali', 'Itim', sans-serif", fontSize: 20px, fontWeight: 400, letterSpacing: 0.02em }
  body: { fontFamily: "hand-drawn rounded monospace, e.g. 'Mali', sans-serif", fontSize: 16px, fontWeight: 400, lineHeight: 1.3 }
  label: { fontFamily: "hand-drawn rounded monospace, e.g. 'Mali', sans-serif", fontSize: 12px, fontWeight: 400, letterSpacing: 0.04em }
  number: { fontFamily: "hand-drawn rounded monospace, e.g. 'Mali', sans-serif", fontSize: 18px, fontWeight: 400 }
spacing:
  base: 4px
  scale: [4, 8, 12, 16, 24]
rounded:
  sm: 4px
  md: 8px
  lg: 12px
borders:
  ink: "2px solid #30312E"
  ink-thick: "3px solid #30312E"
shadows:
  none: "none"
components:
  top-bar: { backgroundColor: "{colors.wood-light}", textColor: "{colors.ink}", border: "{borders.ink}", rounded: "0", height: 48px }
  button-primary: { backgroundColor: "{colors.coral}", textColor: "{colors.white}", border: "{borders.ink}", rounded: "{rounded.md}", padding: 6px 14px }
  side-tab: { backgroundColor: "transparent", textColor: "{colors.ink}", activeBackground: "{colors.coral-bright}", rounded: "{rounded.lg}", padding: 10px 24px }
  item-card: { backgroundColor: "{colors.card}", border: "{borders.ink}", rounded: "{rounded.sm}", padding: 8px }
  price-pill: { backgroundColor: "{colors.white}", textColor: "{colors.ink}", border: "{borders.ink}", rounded: "{rounded.sm}", padding: 4px 12px }
  name-plate: { backgroundColor: "{colors.wood-label}", textColor: "{colors.white}", border: "{borders.ink}", rounded: "{rounded.sm}", padding: 2px 8px }
  icon-tile: { backgroundColor: "{colors.sky-icon}", border: "{borders.ink}", rounded: "{rounded.md}", size: 44px }
  currency-chip: { backgroundColor: "{colors.card}", textColor: "{colors.ink}", border: "{borders.ink}", rounded: "{rounded.md}", padding: 4px 10px }
---

## Design Analysis: Adorable Home

> Phân tích bằng skill `anydesign`. Ngày: 2026-12-04. Trọng tâm: design system + gợi ý áp dụng cho Nhà trọ Meli.

### Source

- 6 ảnh App Store (iPhone, 2688×1242) của HyperBeard: banner giải thưởng, chọn nhân vật, phòng khách, sân vườn, máy ảnh, màn Shop.
- Cách lấy: xem ảnh trong trình duyệt, lấy mã màu bằng cách đọc điểm ảnh (canvas) + màu chiếm diện tích lớn nhất. Không tải file về máy.
- Giới hạn: chỉ ảnh quảng cáo, không có trạng thái bấm/hover, không có font gốc, kích thước px quy đổi từ ảnh nên là ⚠️ ước lượng.

### TL;DR

Mọi thứ — kể cả nút bấm — đều được **vẽ tay viền mực đen ~2–3px** trên nền kem, màu phẳng không bóng đổ. UI giả làm vật liệu trong nhà (ván gỗ, giấy, bảng tên gỗ) nên hoà vào cảnh. Màu cam san hô `#EE754D` là điểm nhấn duy nhất, dành cho tim (tiền), nút hành động và tab đang chọn.

### 1. Visual identity

#### 1.1 Surface description

- **Tính cách:** ấm, hiền, đời thường, hơi hài hước, chậm rãi. ✅
- **Mood:** buổi chiều cuối tuần ở nhà với mèo; nắng nhẹ, không có gì gấp. ✅
- **Tham chiếu phong cách:** truyện tranh webtoon nét mảnh–dày đều, minh hoạ phẳng kiểu Hàn/Nhật, "Neko Atsume" gần nhất về tinh thần. ⚠️
- **Mật độ thông tin:** thấp ở cảnh chơi (chỉ 1 chip tiền + 3 icon góc), trung bình ở Shop (lưới 3 cột). ✅
- **Định vị:** game thư giãn cho người lớn trẻ, thích sưu tầm và trang trí, không cạnh tranh. ⚠️

#### 1.2 Brand voice / Atmosphere

Game tin rằng người chơi đến để **nghỉ**, không để bị thúc giục. Vì vậy UI không được "hét": không gradient, không bóng, không nhấp nháy, chữ không đậm. Giao diện nói cùng một giọng với cảnh vẽ — cũng nét mực, cũng giấy kem, cũng gỗ — để người chơi không cảm thấy bước ra khỏi ngôi nhà khi mở menu.

#### 1.3 The "ONE brand thing"

- **Thứ đó:** viền mực đen đều nét (`{colors.ink}` #30312E, ~2–3px) bao quanh MỌI vật thể — nhân vật, đồ đạc, nút, thẻ, chip.
- **Vì sao mang thương hiệu:** biến UI thành một phần của tranh; bỏ viền đi là game trông như app mua sắm bình thường.
- **Phần còn lại tiết chế quanh nó:** màu phẳng, ít độ đậm, không bóng đổ, chữ mảnh.
- **Có ở đâu / không ở đâu:** có ở mọi vật thể và UI; không có ở nền trời, nền giấy trang và chữ.

### 2. Design System (tokens)

#### 2.1 Colors

| Token | Hex | Role | Where it appears | Confidence |
|---|---|---|---|---|
| `ink` | #30312E | Viền + chữ chính | Mọi viền, chữ menu, giá | ✅ đọc pixel |
| `paper` | #FAF7EE | Nền trang | Nền Shop, cột tab trái | ✅ |
| `card` | #F5ECC6 | Nền thẻ | Ô sản phẩm Shop, chip tiền | ✅ |
| `wood-light` | #DEC67A | Thanh trên cùng | Header "Shopping" vân gỗ | ✅ |
| `wood-label` | #B99671 | Bảng tên | Nhãn tên sản phẩm | ✅ |
| `wood-dark` | #A4643C | Đồ gỗ đậm | Tủ, bàn, cầu thang | ⚠️ |
| `coral` | #EE754D | Điểm nhấn duy nhất | Tim/tiền, nút "More", tab chọn | ✅ |
| `sky-icon` | #B2E4EC | Nền icon | Icon cửa hàng (nhà) | ✅ |
| `white` | #FFFEFB | Ô giá, chữ trên nền màu | Ô giá, chữ "More" | ✅ |
| `floor` | #D4C49C | Sàn gỗ cảnh | Phòng khách (14% diện tích) | ✅ |
| `grass` | #ACC464 | Cỏ | Sân vườn (19% diện tích) | ✅ |
| `pool` | #6CDCFC | Nước | Hồ bơi | ⚠️ |

Toàn bộ bảng màu **ngả vàng ấm** (trắng cũng là #FFFEFB, không phải #FFFFFF). Không có chế độ tối.

#### 2.2 Typography

- **Font:** chữ vẽ tay, tròn, độ rộng gần đều (gần monospace), không có chữ đậm. Không nhận ra font gốc ⚠️ — có thể là font riêng của HyperBeard.
- **Thay thế gợi ý:** `Mali` (có tiếng Việt, Meli đang dùng) hoặc `Itim`.

| Token | Size | Weight | Line-height | Use |
|---|---|---|---|---|
| `title` | ~20px | 400 | 1.2 | "Shopping", tiêu đề màn |
| `body` | ~16px | 400 | 1.3 | Tab trái (Lounge, Garden…) |
| `number` | ~18px | 400 | 1 | Giá, số tim |
| `label` | ~12px | 400 | 1 | Tên sản phẩm trên bảng gỗ |

Chữ viết hoa chữ cái đầu (Title Case), không VIẾT HOA HẾT, giãn chữ nhẹ. Không dùng đậm ở đâu cả.

#### 2.3 Spacing

Bội số 4px ⚠️: 4 / 8 / 12 / 16 / 24. Thẻ Shop cách nhau ~16px, sản phẩm có ~12px khoảng thở trong thẻ.

#### 2.4 Radii

Bo góc nhỏ và ít: 4px (thẻ, ô giá, bảng tên), 8px (nút, icon), 12px (tab chọn). Không có hình viên thuốc (pill). ⚠️

#### 2.5 Elevation system

| Level | Name | Treatment | Use |
|---|---|---|---|
| 0 | Phẳng | Màu nền, không viền | Nền trang, trời |
| 1 | Vật thể | Viền mực 2px | Thẻ, chip, nút |
| 2 | Nổi | Viền mực 2–3px + nền màu đậm hơn | Tab chọn, nút More |

Triết lý: **không dùng bóng đổ** — độ nổi đến từ viền và màu nền. Chiều sâu trang trí: vân gỗ vẽ tay trên header, vệt mờ nhạt trên nền giấy.

#### 2.6 Borders

2px `{colors.ink}` mọi nơi; đinh/chấm nhỏ ở mép thanh gỗ header. Nét hơi run, không thẳng tắp như vector máy. Trạng thái focus chưa thấy ❓.

#### 2.7 Accessibility quick-check

- Chữ `ink` trên `paper` 12.2:1, trên `card` 11.0:1, trên `wood-light` 7.8:1 — đều đạt AA.
- Chữ trắng trên `coral` chỉ 2.86:1 — **không đạt**; chữ `ink` trên `coral` 4.54:1 đạt AA.
- Chữ trắng trên `wood-label` 2.72:1 — không đạt (game bù bằng viền chữ).

### 3. Components Inventory

#### 3.1 Generic components

#### top-bar
- Thanh ngang vân gỗ `{colors.wood-light}` (#DEC67A), chia 3 ô ván có đinh góc.
- Trái: icon về nhà; giữa: tiêu đề; phải: chip tiền + nút More.
- Cao ~48px. ⚠️

#### button-primary
- Nền `{colors.coral}` (#EE754D), chữ trắng, viền mực, bo 8px.
- 1 biến thể thấy được ("More"). Trạng thái bấm chưa thấy ❓.

#### side-tab
- Danh sách chữ dọc trên nền giấy; tab đang chọn được bọc khối `{colors.coral-bright}` (#F97C54) bo 12px.
- Tab chưa chọn: chỉ chữ, không nền.

#### item-card
- Nền `{colors.card}` (#F5ECC6), viền mực, bo 4px; bên trong có đốm sáng kem sau đồ vật.
- Cấu trúc: bảng tên gỗ (trên) → hình món đồ → ô giá (dưới).

#### price-pill
- Ô trắng viền mực bo 4px, tim cam + số. Dùng cho mọi giá.

#### name-plate
- Bảng gỗ `{colors.wood-label}` (#B99671), chữ trắng nhỏ, viền mực.

#### icon-tile
- Ô vuông ~44px bo 8px, viền mực; nền xanh trời (icon nhà) hoặc vàng (icon CAT); icon vẽ cùng nét với cảnh.

#### currency-chip
- Chip trên góc phải màn chơi: tim cam có dấu "+", số tim, nền kem viền mực.

#### 3.2 Signature components

- **UI-là-đồ-vật:** header là tấm ván gỗ đóng đinh, tên sản phẩm là bảng gỗ, icon Shop là mái hiên cửa hàng. Mỗi khung UI đều là một vật có thật trong nhà.
- **Khung máy ảnh:** chụp ảnh qua màn hình một chiếc máy ảnh số vẽ tay, có hai bàn tay cầm; nút "Save" là phím trên thân máy.
- **Tim làm tiền tệ:** tiền là trái tim cam — gắn việc mua sắm với tình cảm chứ không với tiền.

### 4. Layout & Composition

#### 4.1 Grid & containers

Màn ngang (landscape). Shop: cột tab trái ~20% chiều rộng + lưới 3 cột thẻ, header full chiều ngang. Phân cấp bằng màu nền (coral > gỗ > kem > giấy), không bằng cỡ chữ.

#### 4.2 Composition patterns

- **Cảnh chơi toàn màn hình** góc nhìn nghiêng từ trên (isometric nhẹ), UI dồn vào góc phải (chip trên, icon dưới).
- **Lưới catalogue** 3 cột cuộn dọc với tab danh mục bên trái.
- **Khung-trong-khung** (máy ảnh) cho tính năng đặc biệt.

#### 4.3 Responsive behavior

Chỉ thấy iPhone ngang ❓. Icon góc ~44px đạt mức chạm tối thiểu. Không có thông tin máy tính bảng.

#### 4.4 Image behavior

- Toàn bộ minh hoạ phẳng nét mực, màu phẳng, đổ bóng bằng mảng màu đậm hơn (không gradient).
- Thú cưng dễ thương (mèo, chó shiba, gấu trúc đỏ) rải khắp cảnh, mặt cười tối giản.
- Nhân vật người tỉ lệ thật, đa dạng màu da, nét mặt tối giản (mắt chấm).

### 5. Reconstruction Notes

**Áp dụng cho Nhà trọ Meli (HTML/CSS, đang có `--ink`, `--cream`, `--coral`, font Mali):** Meli đã rất gần hệ này. Khác biệt chính: Meli dùng nâu đỏ (`--ink:#3b2a20`) và cam đậm hơn (`--coral:#ff7a59`), Adorable Home dùng mực xám-đen trung tính và nền vàng-kem.

Quick wins:
1. Viền 2px màu mực cho MỌI nút/thẻ/chip; bỏ `box-shadow`.
2. Ô giá trắng viền mực + icon tiền, dùng thống nhất ở siêu thị/bếp.
3. Tên món dưới dạng "bảng gỗ" nhỏ thay cho chữ trơn.

Chỗ khó:
- Nét "run tay": dùng SVG filter `feTurbulence` nhẹ hoặc `border-radius` không đều (Meli đã có `--sk`).
- Vân gỗ header: SVG pattern hoặc ảnh nền nhỏ lặp.
- Giữ mọi màu ngả ấm — kể cả trắng.

Trạng thái cần tự định nghĩa: bấm (nút lún 2px), khoá/không đủ tiền (xám + mờ), mới (chấm cam).

| Layer | Confidence | Why |
|---|---|---|
| Màu | ✅ | Đọc pixel từ ảnh gốc |
| Chữ | ⚠️ | Font không nhận ra, cỡ quy đổi từ ảnh |
| Component | ⚠️ | Chỉ 1 màn Shop, không có trạng thái |
| Layout | ⚠️ | Chỉ iPhone ngang |

### 6. Do's and Don'ts

#### Do
- Viền `{colors.ink}` (#30312E) 2px cho mọi vật thể và UI — đây là chữ ký.
- Dành `{colors.coral}` (#EE754D) cho tiền, nút hành động và tab đang chọn.
- Dùng nền `{colors.paper}` (#FAF7EE) / `{colors.card}` (#F5ECC6) thay cho trắng tinh.
- Thiết kế khung UI như đồ vật trong nhà (ván gỗ, bảng tên, mái hiên).
- Đặt chữ `ink` lên nền coral khi chữ nhỏ (đạt 4.54:1).

#### Don't
- Không dùng bóng đổ, gradient hay hiệu ứng bóng loáng.
- Không dùng chữ đậm hay VIẾT HOA TOÀN BỘ.
- Không thêm màu nhấn thứ hai cạnh coral trong UI.
- Không bo góc tròn lớn kiểu viên thuốc — giữ 4–12px.
- Không dùng #FFFFFF hay #000000 thuần.

### 7. Open Questions

- Font gốc là gì — cần ảnh chữ lớn hoặc file game.
- Hiệu ứng bấm, chuyển màn, hộp thoại xác nhận — cần quay video màn hình khi chơi.
- Bố cục dọc/iPad — cần ảnh chụp trên thiết bị khác.

### 8. Companion files

- `design-tokens.json` — token dạng DTCG, tạo từ frontmatter.
- Ảnh nguồn: 6 ảnh App Store (chỉ xem trực tuyến, không lưu).
