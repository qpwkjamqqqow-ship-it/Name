# Nông Trại Xanh V9.4: review của một senior khó tính

30 thg 12, 2026 · @Faahah

## Phán quyết

Nội dung phong phú, nhưng V9.4 chưa sẵn sàng phát hành: mở hai tab là mất tiến trình, và nhiều tính năng ghi trên màn hình không tồn tại. Mình chấm 4/10.

| Tiêu chí | Điểm /10 | Vì sao |
| --- | --- | --- |
| Ý tưởng và lượng nội dung | 7,5 | 66 cây, 24 công thức, 19 loại đất, 8 thú cưng |
| Đúng như quảng cáo | 3 | Buff vùng, tim thú cưng, nâng cấp xưởng không chạy |
| Cân bằng kinh tế | 3 | 17/24 công thức lỗ; nút Qua ngày in ra tiền |
| An toàn dữ liệu | 5 | Đọc save cẩn thận, ghi save nguy hiểm |
| Hiệu năng | 4 | Khoảng 2.000 vật thể phải vẽ; hiệu ứng rò rỉ bộ nhớ |
| Điện thoại và trợ năng | 4 | Hộp hướng dẫn che nút Qua ngày; nút và chữ quá nhỏ |
| Chất lượng code | 3,5 | Bản vá chồng nhau, mã chết, không có kiểm thử |

Điểm số là đánh giá của mình, không phải số đo.

### Năm việc sửa trước

1. Chỉ cho một tab được ghi save. Người chơi mất tiến trình dù không bấm gì sai.
2. Ẩn ngay những lời hứa chưa chạy, rồi cài lại từng cái.
3. Định giá lại 17 công thức đang lỗ.
4. Kiểm tra khoảng cách khi bấm, và giới hạn nút Qua ngày.
5. Gọi `dispose()` cho các hiệu ứng.

## Tổng quan: kiến trúc, quy mô, điểm làm tốt

Đây là một game giàu nội dung, gói trong một file HTML duy nhất, và đã lớn quá sức chứa của cách viết đó. Bảng dữ liệu (cây, công thức, thời tiết, vùng đất) nhiều và khá gọn. Phần nối dữ liệu với luật chơi thì đứt ở nhiều chỗ.

| Hạng mục | Đếm khi chạy game |
| --- | --- |
| Mã nguồn | 3.497 dòng, 310 KB, trong đó khoảng 277 KB là JavaScript |
| Cây trồng / công thức chế biến | 66 / 24 |
| Loại đất / khu vực bản đồ | 19 / 14 |
| Ô ruộng | 430, mở sẵn 30 |
| Thú cưng / thành tựu | 8 / 22 |
| Điểm tài nguyên / NPC / loại cá / xưởng | 16 / 4 / 6 / 6 |
| Dung lượng một bản lưu mới | khoảng 111 KB |

Công nghệ: JavaScript thuần, Three.js r128 và Tailwind Play CDN 3.4.17 nạp từ CDN, lưu bằng localStorage, âm thanh WebAudio, bản đồ nhỏ vẽ bằng canvas 2D.

| Dòng | Nội dung |
| --- | --- |
| 1-473 | HTML, CSS, giao diện |
| 474-1270 | Bảng dữ liệu, địa hình, lưu và tải, luật chơi cơ bản |
| 1275-2440 | Texture vẽ bằng canvas, dựng cảnh 3D |
| 2447-2978 | Tương tác, chuột và cảm ứng, bản đồ nhỏ, sang ngày, vòng lặp chính |
| 2983-3245 | Vẽ giao diện, gắn sự kiện, khởi động |
| 3248-3386 | Khối “Mở rộng v11”: tạo nhân vật, trang trí, hướng dẫn |
| 3388-3494 | Khối “V9.3”: va chạm, giếng, chất lượng đồ họa, khôi phục WebGL |

Những thứ làm tốt, nên giữ khi sửa:

- Đọc save có chuỗi dự phòng và giữ lại bản hỏng. Đã thử, chạy đúng.
- Bước thời gian bị chặn ở 0,05 giây (dòng 2748), nên rời tab rồi quay lại không làm cây nhảy cóc.
- Mây và rừng cây dùng InstancedMesh (từ dòng 1747).
- Có xử lý mất ngữ cảnh WebGL (dòng 3444-3446) và lùi giờ câu cá khi tab bị ẩn (dòng 2655). Hai chi tiết nhiều người bỏ qua.
- Bảng dữ liệu tách khỏi mã xử lý, nên chỉnh cân bằng rất rẻ.
- Khởi động và chạy 300 khung hình không ném lỗi JavaScript nào (với thư viện 3D giả lập).

## Lỗi nghiêm trọng, đã chạy kiểm chứng

Sáu lỗi dưới đây đều tái hiện được khi chạy game. Lỗi 1 làm mất tiến trình của người chơi, nên sửa trước mọi thứ khác.

| # | Lỗi | Mức | Dòng |
| --- | --- | --- | --- |
| 1 | Mở hai tab là mất tiến trình | Nghiêm trọng | 1167, 2974 |
| 2 | Bấm chuột tác động được ở mọi khoảng cách | Cao | 1368, 2639-2644 |
| 3 | Đơn hàng thành phẩm biến mất, không quay lại | Cao | 1052, 1090, 2719, 3110 |
| 4 | 22:00 tự sang ngày mà không báo | Vừa | 2916 |
| 5 | Đất khô dù đang mưa hoặc có vòi tưới | Vừa | 2409, 2483 |
| 6 | Không tải được three.js: game chạy dở, trừ tiền nhiều lần | Vừa | 3098, 3237 |

### 1. Mở hai tab là mất tiến trình

**Tái hiện:** mở game ở tab A và tab B. Ở tab A thu hoạch và kiếm lên 5.410 xu rồi đóng. Để tab B yên 17 giây. Mở lại game: còn 220 xu.

**Nguyên nhân:** mỗi tab tự ghi đè toàn bộ trạng thái của nó mỗi 15 giây (dòng 1167) và thêm mỗi 12 giây trong vòng lặp (dòng 2974). Không tab nào kiểm tra xem bản lưu đã bị tab khác cập nhật hay chưa.

**Sửa:** tab nào thấy tab khác vừa ghi thì tự khóa, để chỉ còn một tab được lưu.

```js
let locked = false;
addEventListener('storage', e => {
  if (e.key !== 'nong_trai_xanh_save_v9') return;
  locked = true;              // tab khác đang giữ bản lưu
  showLockOverlay();          // lớp phủ chặn thao tác, mời tải lại trang
});
// dòng đầu của saveGame():
if (locked) return;
```

### 2. Bấm chuột tác động được ở mọi khoảng cách

**Tái hiện:** chạy đúng trình xử lý bấm chuột của game, giả lập tia chiếu trúng một ô cách nhân vật 798 đơn vị 3D: cà rốt được gieo. Một điểm tài nguyên cách 724 đơn vị cũng nhặt được.

**Nguyên nhân:** `INTERACT_RANGE_3D = 12` được khai báo (dòng 1368) nhưng không nơi nào đọc. Phím E chỉ nhặt tài nguyên trong khoảng 11 đơn vị, nên hai cách điều khiển theo hai luật khác nhau. Camera lại kéo ra xa tới 580, nên người chơi thấy và bấm được gần cả bản đồ.

**Sửa:** kiểm tra khoảng cách trước khi gọi `interactPlot` hoặc `harvestWorldNode`; nếu xa thì cho nhân vật đi tới.

```js
const near = (x, y) =>
  Math.hypot(x - state.player.x, y - state.player.y) * S3D <= INTERACT_RANGE_3D;
```

### 3. Đơn hàng thành phẩm biến mất

**Tái hiện:** bản lưu thử có sẵn 1 đơn thành phẩm. Giao 300 đơn liên tiếp, không đơn thành phẩm nào xuất hiện nữa.

**Nguyên nhân:** `generateQuests` chỉ tạo đơn thành phẩm ở phần tử thứ ba (`i === 2`, dòng 1052). Mọi chỗ bù đơn lại lấy phần tử đầu tiên: `generateQuests(lv)[0]`. Chỉ nút “Đổi đơn” tốn 20 xu mới có lại.

**Sửa** (thay ở cả ba dòng 1090, 2719, 3110):

```js
const nextQuest = lv => generateQuests(lv)[Math.floor(Math.random() * 3)];
```

### 4. 22:00 tự sang ngày mà không báo

**Tái hiện:** đặt đồng hồ ngay trước 22:00 rồi chạy 2 khung hình. Ngày 1 thành ngày 2, không hộp thoại, không thông báo nào về ngày mới.

**Hậu quả:** giá chợ đổi, thời tiết đổi, sâu mọc, đất khô mà người chơi không hiểu vì sao. Một ngày chỉ dài khoảng 167 giây thật, nên chuyện này xảy ra liên tục.

**Sửa:** gọi `nextDay(true)` ở dòng 2916, hoặc ít nhất hiện một thông báo tóm tắt.

### 5. Đất khô dù đang mưa hoặc có vòi tưới

**Tái hiện:** thu hoạch cây mọc lại nằm cạnh vòi tưới thì ô chuyển từ đã tưới sang khô. Gieo hạt lúc trời đang mưa thì ô vẫn khô.

**Nguyên nhân:** dòng 2409 chỉ giữ nước khi trời mưa hoặc giông, không gọi lại vòi tưới. Dòng 2483 sau khi gieo chỉ gọi `applySprinklers()`, bỏ qua mưa. Ô khô lớn chậm còn 22% tốc độ.

**Sửa:**

```js
// dòng 2409, sau khi thu hoạch
plot.watered = getWeather().autoWater;
applySprinklers();
// dòng 2483, sau khi gieo
applySprinklersAndRain();
```

### 6. Không tải được three.js

**Tái hiện:** chạy game khi thiếu thư viện three.js (mất mạng, CDN bị chặn). Có cảnh báo nhưng bảng bên vẫn dùng được: đồng hồ và cây đứng yên, nút dịch chuyển ném lỗi, mua thú cưng ném lỗi `THREE is not defined` sau khi đã trừ tiền. Bảng không vẽ lại nên nút mua còn nguyên: bấm 3 lần mất 360 xu cho một con gà giá 120.

**Nguyên nhân:** khi không có 3D, `window.onload` (dòng 3235-3237) không khởi động vòng lặp game. Nó chỉ vẽ giao diện một lần rồi làm mới HUD, còn mã mua thú và dịch chuyển không kiểm tra cảnh 3D có tồn tại không.

**Sửa:** đóng gói three.js kèm game. Nếu vẫn lỗi thì chặn cả màn hình, đừng chạy nửa vời.

## Tính năng quảng cáo nhưng không chạy

Phần lớn lời hứa về vùng đất, thú cưng và nâng cấp xưởng chỉ tồn tại dưới dạng chữ. Đây là lỗi nặng nhất về lòng tin: người chơi có thể bỏ 980 xu mua cáo để đào một kho báu không tồn tại.

### Buff vùng đất

Trường `perk` của `ZONES` (dòng 749-768) chỉ được in ra màn hình. Luật chơi không dùng nó.

| Lời hứa | Thực tế | Dòng |
| --- | --- | --- |
| +10% đến +25% tốc độ lớn | Không có. Đã thử 6 vùng: cà chua sau 10 giây đạt 38%, bằng hệt vùng không có perk | 2919-2924 |
| +10% đến +40% giá bán (8 vùng) | Không có. Sen tuyết bán 1.320 xu dù trồng ở đâu; đúng lời hứa Đỉnh Tuyết phải là 1.940 | 1209-1218, 3089-3090 |
| +15% và +20% XP (Vườn Chợ Quê, Đồi Đá) | Không có. Thu hoạch đều được 12 XP | 2403 |
| −40% sâu bệnh (Rừng Cổ Thụ) | Không có. Tỉ lệ sâu không đọc vùng | 2714 |
| +10% đến +12% Sao Vàng (Đồng Hoa, Sa Mạc, Biển) | Không có. Chỉ Đồi Nắng +8% chạy | 2393 |
| Giữ ẩm (Đầm Sen, Biển, Rừng Trúc) | Không có. Chỉ Bờ Suối giữ 50% qua đêm | 2716 |

Ngoài hai buff đang chạy đó, vùng đất chỉ khác nhau ở cây hợp đất: lớn nhanh hơn 22% và thêm 6% Sao Vàng (dòng 2923, 2393). Sửa giá cần thêm một bước: kho chỉ lưu `{normal, gold}` theo loại cây (dòng 2396-2397), thông tin vùng đã mất từ lúc thu hoạch. Phải tính giá ngay khi thu hoạch, hoặc lưu kho theo vùng.

### Thú cưng

Có đủ 8 thú, chạy 150 giây: sâu vẫn còn nguyên 4/4, xu, hạt và phân không đổi, mọi thú vẫn 1 tim.

| Thú | Phần đang chạy | Phần không có |
| --- | --- | --- |
| Gà | +3% giá bán | Đẻ trứng xu, giảm hồi chiêu khi nắng |
| Cún | −25% sâu, giông chặn 100% | Tự diệt sâu |
| Vịt | 10% tưới không tốn nước | Tự tưới 1-3 ô, thưởng khi mưa |
| Thỏ | +8% tốc độ lớn | Rơi hạt giống |
| Mèo | +6% Sao Vàng | Thưởng xu may mắn |
| Ếch | +15% lớn khi sương, gấp đôi khi mưa hoặc giông | Tự tưới ô |
| Ong | 12% thu gấp đôi hoa, quả và đặc sản | Không thiếu gì đáng kể |
| Cáo | +12% XP | Đào kho báu và phân bón |

Tim không bao giờ tăng vì `addPetAffXp` (dòng 1228) không ai gọi. Do đó các mức tối đa quảng cáo (9%, 65%, 36%) không thể đạt. `activeCd`, `favoriteFood`, `PET_COOLDOWN_SEC` khai báo xong để đó. Hướng dẫn (dòng 3348) vẫn bảo “Chăm sóc và cho ăn món yêu thích để tăng ❤️” nhưng không có nút nào để làm.

### Những lời hứa khác

| Lời hứa | Thực tế | Dòng |
| --- | --- | --- |
| Nâng cấp xưởng để làm nhanh hơn | Không có nút nâng cấp, xưởng mãi ở Lv.1, `upgradeCosts` không được đọc | 882-887, 3346 |
| Điểm tài nguyên có thưởng thêm (`bonusDrop`) | Không bao giờ rơi. Ép số ngẫu nhiên về 0 vẫn 0/16 | 715-730, 2502-2514 |
| Gió mát tiết kiệm 15% thể lực | Thao tác tốn 2 hoặc 3 không giảm gì, do làm tròn | 1242 |
| Giông tốn thể lực x1,25, Nắng gắt x1,3 | Thao tác tốn 2 thành 3, tức +50% | 1242 |
| Nắng gắt: cây nhiệt đới lớn +25% | Không có. Xoài và lúa mì lớn như nhau | 792, 877 |
| Nắng gắt: đất khô nhanh | Không có. Cờ `midDayDryDone` được đặt mà không dùng | 2701 |
| Tuyết: cây vụ Đông +20% giá | Áp cho mọi cây. Cà chua vụ Hạ tăng từ 52 lên 62 | 793, 1218 |
| Nút camera có Flycam | Chỉ có theo nhân vật và toàn cảnh | 304, 3159-3163 |
| Bấm bản đồ nhỏ để di chuyển nhanh | Nhân vật đi bộ theo đường thẳng tới đó | 292, 2690-2695 |
| Sương sớm: giữ ẩm tốt hơn | Không có. Không dòng nào xử lý độ ẩm riêng cho sương | 789, 2716 |

## Gameplay và kinh tế

Nền kinh tế hỏng ở hai đầu: chế biến làm mất tiền ở 17 trên 24 công thức, còn tiền thì in ra được bằng nút Qua ngày.

### Chế biến là bẫy lỗ

So ở giá gốc, bán thẳng nguyên liệu so với bán thành phẩm:

| Công thức | Bán nguyên liệu | Bán thành phẩm | Chênh |
| --- | --- | --- | --- |
| Mứt táo tuyết mật | 3.140 | 920 | −2.220 |
| Tinh chất Sâm Tuyết | 3.680 | 1.950 | −1.730 |
| Socola Mắc Ca | 2.500 | 1.280 | −1.220 |
| Cà phê rang mộc | 1.500 | 460 | −1.040 |
| Bột ca cao nguyên chất | 1.460 | 490 | −970 |
| Tinh dầu oải hương | 1.100 | 520 | −580 |

Chỉ 7 công thức có lãi, từ +21 đến +85 xu. Thực tế còn tệ hơn: nông sản được hưởng giá mùa và giá chợ khi bán, thành phẩm thì không (dòng 3091), chưa kể tiền mở xưởng và thời gian chờ. Người chơi biết tính sẽ gần như bỏ qua xưởng, tức là mất cả một tầng gameplay.

**Sửa:** đặt giá thành phẩm bằng giá nguyên liệu nhân 1,3 đến 1,8 tùy bậc, rồi thêm một kiểm thử bắt mọi công thức phải có lãi.

```js
const inputValue = r => Object.entries(r.inputs)
  .reduce((s, [k, n]) => s + n * parseInputKey(k).def.sellPrice, 0);
RECIPE_LIST.forEach(r =>
  console.assert(r.sellPrice >= inputValue(r) * 1.3, 'Lỗ: ' + r.id));
```

### Nút Qua ngày phá mọi đồng hồ

Nút này miễn phí, bấm bao nhiêu lần cũng được, nạp đầy thể lực và nước.

- Cây đã tưới được cộng 35% (55% nếu bón phân) bất kể thời gian lớn. Sâm Tuyết cần 130 giây, nhưng ba lượt tưới rồi bấm Qua ngày là chín. Hạt 480 xu, bán gốc 1.680 xu.
- Tài nguyên mọc lại theo số ngày. Sau khi nhặt hết 16 điểm, bấm Qua ngày 1 đến 5 lần thì số điểm mọc lại là 7, 10, 14, 14, 16. Gộp với lỗi bấm từ xa, đứng một chỗ cũng thu được tới 1.265 xu mỗi vòng.

**Sửa:** chỉ cho Qua ngày từ 18:00 giờ game (cách nhau ít nhất khoảng 2 phút thật), và cho cây lớn đúng bằng số giây bị bỏ qua thay vì cộng 35% cố định.

### Câu cá lấn át trồng trọt đầu game

| Thời tiết | Xu trung bình mỗi lần câu | Thể lực |
| --- | --- | --- |
| Nắng | 71,8 | 4 |
| Mưa | 92,8 | 4 |
| Cầu vồng | 108,2 | 3 |

Trời nắng là 18 xu mỗi điểm thể lực. Câu cá không tốn vốn, không chiếm đất, cá cắn sau 1,1 đến 2,5 giây. Cây cấp 1 thu một lần tốt nhất (cà chua, cải thìa) chỉ đạt 15 xu mỗi điểm thể lực, lúa mì chỉ 6. Nên giới hạn lượt câu mỗi ngày hoặc giảm giá cá.

### Những lỗ nhỏ khác

- Thành tựu “Mở khóa 15 ô đất” (150 xu) được trao không công, vì game mở sẵn 30 ô (dòng 938).
- Bấm vào cây có sâu bằng dụng cụ thường sẽ diệt sâu miễn phí và được 4 XP (dòng 2470). Xịt sâu lại tốn 2 thể lực cho cùng việc (dòng 2460), nên chỉ đáng dùng khi nhiều sâu nằm sát nhau.
- Tưới nước không tốn thể lực; nút Thu hoạch tất cả miễn phí và không cần đến gần (dòng 3168).

## Hiệu năng và bộ nhớ

JavaScript không phải nút thắt. Vấn đề là quá nhiều vật thể phải vẽ, và hiệu ứng tạo ra không bao giờ được giải phóng. Mình không đo được FPS vì môi trường thử dùng thư viện 3D giả lập, không có GPU. Các số dưới đây là đếm đối tượng, không phụ thuộc máy.

### Quá nhiều lệnh vẽ

| Đếm trong cảnh | Game mới | Trồng kín 430 ô, 8 thú |
| --- | --- | --- |
| Mesh và sprite đang hiển thị | 2.018 | 2.301 |
| Mesh bật đổ bóng (bị vẽ thêm một lần) | 831 | 1.368 |
| Trần lệnh vẽ mỗi khung hình | khoảng 2.900 | khoảng 3.700 |

Camera gần sẽ lọc bớt phần ngoài khung, camera toàn cảnh thì thấy phần lớn. Với WebGL trên điện thoại, nên giữ ở mức vài trăm.

Nguồn chính là các ô ruộng (dòng 2197-2224). Mỗi ô tạo riêng khung luống, thân, quả, biểu tượng và 5 material. Tấm đất phẳng cũng bật đổ bóng (dòng 2204). Game mới còn có 400 biểu tượng ổ khóa, mỗi cái một lệnh vẽ.

**Sửa:** gom đất và khung luống vào vài InstancedMesh (vài lệnh vẽ thay cho 860), bỏ đổ bóng ở đất, chỉ hiện ổ khóa gần người chơi.

### Rò rỉ bộ nhớ GPU

| Thao tác (tạo mới / giải phóng) | Geometry | Material | Texture |
| --- | --- | --- | --- |
| Thu hoạch tất cả 100 ô chín | 1.200 / 0 | 1.300 / 0 | 100 / 0 |
| 20 lượt câu cá | 1.162 / 0 | 1.122 / 0 | 20 / 0 |
| Đổi ngoại hình nhân vật 20 lần | 230 / 0 | 230 / 0 | 0 / 0 |

Mỗi giọt nước là một `SphereGeometry` và một material mới (dòng 1461). Gợn sóng, chữ bay và cá nhảy cũng vậy. Khi hết hạn, chúng chỉ bị `scene.remove` (dòng 1554, 1563, 1575, 2947), không ai gọi `dispose()`. three.js không tự giải phóng phần này, nên chơi càng lâu càng ngốn bộ nhớ. Riêng một lần Thu hoạch tất cả còn thả cùng lúc 1.200 giọt và 100 dòng chữ vào cảnh.

Màn đổi ngoại hình cũng rò: `dress()` (dòng 3263) gỡ các khối cũ mà không `dispose()`.

**Sửa** (việc nhỏ, lợi lớn):

```js
const DROP_GEO = new THREE.SphereGeometry(0.25, 6, 6);   // dùng chung, tạo một lần
// khi giọt nước hết hạn
scene.remove(s.mesh); s.mesh.material.dispose();
// khi chữ bay hết hạn
scene.remove(f.sp); f.sp.material.map.dispose(); f.sp.material.dispose();
// khi gợn sóng hết hạn
scene.remove(r.mesh); r.mesh.geometry.dispose(); r.mesh.material.dispose();
// trong dress(), trước khi gỡ các khối cũ
P.children.forEach(o => { o.geometry.dispose(); o.material.dispose(); });
```

Thu hoạch hàng loạt chỉ nên hiện một hiệu ứng tổng.

### Bấm chuột quét toàn bộ địa hình

Danh sách bấm được (`pickables`, dòng 1650) chứa cả địa hình 400 × 280 ô lưới, tức 224.000 tam giác (dòng 1664). three.js r128 không có cấu trúc tăng tốc, nên mỗi cú bấm xuống đất phải thử lần lượt. **Sửa:** dò dọc theo tia từng bước và so độ cao bằng `getTerrainY3`.

### Những thứ chưa cần tối ưu

| Việc | Đo trên máy thử | Đánh giá |
| --- | --- | --- |
| Logic JavaScript mỗi khung hình | khoảng 0,2 ms | Ổn |
| Vẽ lại toàn bộ bảng cửa hàng (621 phần tử) | khoảng 1,5 ms | Ổn |
| Một lần lưu game (116 KB) | khoảng 1 ms | Ổn |

Việc tạo 430 chuỗi khóa mỗi khung hình trong `syncPlotVisual` (dòng 2241) và vài `THREE.Color` mới mỗi khung là rác nhỏ. Dọn sau cùng.

## UX, mobile, accessibility

Trên điện thoại, các lớp điều khiển chen nhau và che mất thứ người chơi cần. Về trợ năng thì game gần như chưa làm gì. Phần làm được: menu trượt từ dưới lên, thanh công cụ 6 cột, và danh sách giữ nguyên vị trí cuộn sau khi mua.

### Trên điện thoại (chụp và đo ở 360×740 và 390×844)

| Vấn đề | Đo được |
| --- | --- |
| Hộp hướng dẫn của Cô Ba đè lên thanh trên | Che 100% nút Qua ngày và 44% ô xu, nước, thể lực, cho đến khi làm xong hoặc bấm Bỏ qua |
| Bản đồ nhỏ đè lên nút xoay trái | Che 25% ở 390px, che hết ở 360px. Cảm ứng cũng không kéo để xoay được, nên máy 360px chỉ còn xoay phải |
| Lớp điều khiển che khung 3D | 26% ở 390px, 34% ở 360px |
| Không chụm hai ngón để zoom | Game chỉ zoom bằng lăn chuột; điện thoại chỉ có nút đổi giữa hai góc nhìn |
| Thông tin bị ẩn hẳn dưới 1024px | Khu vực, độ cao, thưởng mùa, mô tả thời tiết, dự báo (dòng 171) |
| Nút nhỏ | 33 trên 36 nút ở màn chính có cạnh ngắn dưới 40px, nhiều nút chỉ 27-28px. Cảm ứng nên đạt 44-48px |
| Chữ nhỏ | 17 trên 26 đoạn chữ ở màn chính dưới 11px |

**Sửa:** trên màn hẹp, đưa hộp hướng dẫn xuống đáy khung 3D; thu bản đồ nhỏ hoặc hạ cụm nút camera xuống một hàng; thêm kéo một ngón để xoay và chụm để zoom bằng Pointer Events; đưa khu vực và dự báo vào một dòng có thể bấm mở.

### Trên máy tính (1366×768)

Trang vừa khít màn hình, nhưng khung 3D chỉ chiếm 41% diện tích. Thanh công cụ xuống 3 hàng. Trên khung 3D còn nổi 14 nút dịch chuyển, 5 nút camera, 4 nút phụ, bản đồ, la bàn và cả joystick cảm ứng. Nên gộp nút dịch chuyển vào một menu và ẩn joystick khi người chơi dùng chuột hoặc bàn phím.

### Bàn phím và trợ năng

| Vấn đề | Chi tiết |
| --- | --- |
| Space không bấm được nút đang chọn | Dòng 3214 chặn Space trên toàn trang. Thử với nút tắt tiếng: Space không làm gì, Enter thì được |
| Hộp thoại không nhận tiêu điểm, Esc không đóng | Mở Cài đặt bằng bàn phím: tiêu điểm vẫn ở ngoài. Esc chỉ đóng menu (dòng 3138) |
| Trình đọc màn hình không biết gì | Không có `role="dialog"`, không có `aria-live`, nên thông báo nổi không được đọc |
| Cấm phóng to trang | `user-scalable=no` ở dòng 5 chặn người cần phóng chữ |

```js
// đầu trình xử lý keydown: để nút và ô nhập tự xử lý Space, Enter
if (e.target.closest('button, input, textarea, select') &&
    (e.code === 'Space' || e.code === 'Enter')) return;
```

## Lưu game, độ bền và bảo mật

Phần đọc save được viết cẩn thận. Phần ghi save thì không: hai tab làm mất tiến trình, và nút xóa dữ liệu xóa luôn cả bản dự phòng.

| Tình huống đã thử | Kết quả |
| --- | --- |
| Bản lưu chính bị hỏng, bản dự phòng còn tốt | Tốt: phục hồi đúng 777 xu, bản hỏng được giữ riêng |
| Hai tab cùng mở | Mất tiến trình (lỗi 1 ở trên) |
| Bấm Xóa dữ liệu rồi xác nhận | Mọi khóa lưu đều thành 220 xu, không còn đường hoàn tác |
| Sửa tay tên khách hàng thành thẻ HTML có mã | Mã chạy |
| Sửa tay số tim thú cưng thành 1.000.000.000 | Ném lỗi `Invalid string length` |

**Xóa là mất hẳn.** Dòng 3189 gọi `saveGame()`, hàm này chép bản cũ sang `_bak`. Sau đó `location.reload()` kích hoạt `pagehide`, gọi `saveGame()` lần nữa và chép bản trắng đè lên `_bak`. Sửa: chép bản cũ sang một khóa riêng, ví dụ `_before_reset`, và có nút khôi phục.

**Chèn mã qua save.** `q.customer` và `q.id` đi thẳng vào `innerHTML` (dòng 3104), còn `sanitizeState` không làm sạch hai trường này (dòng 1089). Hôm nay chỉ chính người chơi sửa được localStorage của mình nên rủi ro thấp. Nó thành lỗ hổng thật ngay khi bạn thêm nhập/xuất save hoặc lưu đám mây. Sửa: thoát ký tự hoặc dùng `textContent`, và chỉ nhận tên khách có trong danh sách.

**Thiếu chặn trên.** Hàm `num()` ở dòng 1074 chỉ chặn số âm, nên số tim khổng lồ làm `'❤️'.repeat()` ở dòng 3096 ném lỗi. Sửa: `Math.min(5, ...)` cho số tim, và đặt trần cho mọi số đọc từ save.

**Phụ thuộc CDN không khóa.** Hai thư viện ở dòng 7 và 8 không có `integrity`. Tailwind Play CDN chỉ dành cho thử nghiệm: nó biên dịch CSS ngay trong trình duyệt người chơi. Nên build CSS một lần và đóng kèm.

## Chất lượng code và kiến trúc nên hướng tới

Code không cẩu thả ở từng dòng, mà hỏng ở cách tổ chức. Bản vá chồng lên bản vá, còn lời mô tả tính năng được viết tay, không nối với logic. Vì vậy tính năng biến mất mà không ai hay.

Một điểm cộng: phân tích tĩnh bằng TypeScript (`checkJs`) không thấy tên nào chưa khai báo, ngoài `THREE` nạp từ CDN.

### Số đo

| Chỉ số | Giá trị |
| --- | --- |
| JavaScript nội tuyến | 3.021 dòng (474-3494), khoảng 277 KB, gói trong một closure |
| Dòng dài hơn 400 ký tự | 21 dòng, dài nhất 912 ký tự (dòng 3038) |
| Hàm dài nhất | `animate` 236 dòng (từ 2743), `buildMapUpgrades3D` 195 (từ 1998), `buildBiomesInstanced` 137 (từ 1774), `renderPanel` 99 (từ 3021) |
| Gán `innerHTML` | 18 chỗ |
| Khối `catch` rỗng | 6, trong đó lỗi ghi đồ trang trí bị nuốt im lặng (dòng 3251) |
| Nhãn phiên bản | Title V9.4, giao diện V9.3, chú thích CSS v14, khóa lưu `save_v9` và `ntx_v11` |

### Bản vá chồng lên bản vá

- Mỗi ô đất dựng sẵn thân và quả mặc định (dòng 2212-2215). Khối V9.3 thay bằng mô hình mới trước khi chúng kịp hiển thị (dòng 3487-3493). Game mới vẫn giữ 426/430 cặp: 852 geometry và 852 material không bao giờ được vẽ.
- Nhân vật dựng hai lần: `buildPlayer3D` dựng xong (dòng 2298), rồi lúc tải trang `dress()` xóa sạch và dựng lại (dòng 3376).
- Đặt hay dỡ đồ xong, va chạm được dựng lại bằng một trình nghe click toàn trang cộng độ trễ 50 ms (dòng 3416), thay vì gọi thẳng `buildColliders()`.
- Vật cản được chọn theo thứ tự thêm vào scene, qua `window.__static` và `window.__mk` (dòng 1642, 1649, 3397). Đổi thứ tự dựng cảnh là đổi luôn va chạm.

### Mã chết

| Nhóm | Tên (dòng) |
| --- | --- |
| Thú cưng làm dở | `PET_COOLDOWN_SEC`, `PET_XP_PER_PET`, `MAX_PET_XP_DAY`, `MAX_FEEDS_DAY` (919), `addPetAffXp` (1228), `favoriteFood`, `synergy` (921-928) |
| Đồ họa bỏ lại | `makeFurrowTex` (1287), `makeEmojiSprite` (1295), `weatherPointMode` (1325), `texBump`, `texGrassBump` (1352-1353), `fishCastRing` (1371) |
| Hàm và dữ liệu không ai đọc | `sampleGridAlt` (586), `bonusDrop` (715-730), `TROPICAL_CROPS`, `COOL_CROPS` (877-878), `upgradeCosts` (882-887) |
| Trạng thái thừa | `INTERACT_RANGE_3D` (1368), `hoverInfo`, `activeSpeech` (1579-1580), `midDayDryDone` (2701), nút ẩn `hudPetBuff` (283) |

`INTERACT_RANGE_3D` cho thấy cái giá của mã chết: giới hạn khoảng cách được khai báo, không ai dùng, và thành lỗi số 2.

### Kiến trúc nên hướng tới

Một nguồn sự thật: con số nào chạy logic thì chính nó sinh ra chữ mô tả.

```js
// dữ liệu chỉ có số, không có câu viết tay
const ZONE_FX = {
  forest:    { growth: 1.20, pest: 0.60 },
  snow_peak: { price: 1.40 },
};
const LABEL = { growth: 'Tốc độ lớn', price: 'Giá bán', pest: 'Sâu bệnh' };
const fx = id => ZONE_FX[id] ?? {};

// chữ sinh từ số, nên không thể hứa thứ không chạy
const perkText = id => Object.entries(fx(id)).map(([k, v]) =>
  `${LABEL[k]} ${v > 1 ? '+' : '−'}${Math.round(Math.abs(v - 1) * 100)}%`).join(', ');

// cùng bảng đó đi vào mô phỏng
spd *= fx(p.zone).growth ?? 1;
```

Kèm một kiểm thử để perk chết không quay lại:

```js
for (const id of Object.keys(ZONE_FX))
  assert.notDeepStrictEqual(simulateDay(id), simulateDay('home'), `perk chết: ${id}`);
```

Tách file theo phụ thuộc một chiều, build bằng Vite và Tailwind CLI, tự phục vụ three.js, bật kiểm tra kiểu qua JSDoc.

![Diagram: Luật chơi tách riêng, kiểm thử được không cần trình duyệt (kiến trúc đề xuất · 6 phần, phụ thuộc một chiều)](images/chart-a00338740e4ac3d8.png)

+ Mũi tên nghĩa là được phép gọi, chỉ đi từ trên xuống
+ main.js · khởi động, vòng lặp, sự kiện
+ render/ · three.js: dựng cảnh, đồng bộ, giải phóng tài nguyên
+ ui/ · bảng điều khiển, HUD, chỉ ghi bằng textContent
+ save/ · một khóa lưu, khóa đa tab, nâng phiên bản save
+ sim/ (highlighted) · cây lớn, thời tiết, giá chợ, đơn hàng: hàm thuần, chạy kiểm thử bằng Node
+ data/ · cây, công thức, vùng đất, thú cưng: chỉ số và chuỗi, không có logic
+ render/ → sim/
+ ui/ → sim/
+ save/ → sim/
+ sim/ → data/
+ main.js → render/, ui/, save/

## Lộ trình sửa và cách đã kiểm chứng

Làm các sửa nhỏ có lợi lớn trước, rồi mới đến tính năng, giao diện và tái cấu trúc.

| Đợt | Việc | Xong khi |
| --- | --- | --- |
| 1. Sửa nhỏ, lợi lớn | Khóa đa tab; sao lưu riêng trước khi xóa; kiểm tra khoảng cách khi bấm; giá công thức và giá cá; chặn Qua ngày liên tục; đơn thành phẩm; mưa và vòi tưới; báo khi sang ngày; `dispose()` hiệu ứng; không trừ tiền khi 3D lỗi; dùng `textContent`; ẩn lời hứa chưa chạy | Sáu lỗi ở trên không tái hiện được; không công thức nào lỗ |
| 2. Giữ lời hứa | Cài buff vùng đất, thú cưng, thời tiết, nâng cấp xưởng và thưởng thêm; hiện lại từng dòng chữ khi đã chạy | Mỗi lời hứa có một kiểm thử riêng |
| 3. Điện thoại và trợ năng | Hộp hướng dẫn, bản đồ nhỏ, cỡ nút và chữ; xoay, zoom cảm ứng; Space, Esc, `aria-live`; cho phóng to trang | Ở 360px không nút nào bị che; nút từ 44px |
| 4. Nền móng | Gộp ô ruộng và cảnh tĩnh bằng `InstancedMesh`; tách module; build và tự phục vụ three.js; xóa mã chết | Lệnh vẽ còn vài trăm; `sim/` có kiểm thử chạy bằng Node |

### Đã kiểm chứng thế nào

- Chạy game trên một bản sao trong Chromium, điều khiển bằng kịch bản Playwright. File gốc không bị sửa.
- Three.js được thay bằng bản giả lập, có đếm số geometry, material và texture được tạo và được giải phóng.
- CSS được dựng bằng Tailwind v4, mô phỏng gần đúng bản v3 mà game tải từ CDN.
- Đồng hồ và khung hình được điều khiển bằng tay, nên các bước tái hiện lặp lại được.
- Phân tích tĩnh bằng TypeScript, và chụp giao diện ở 360×740, 390×844, 1366×768.
- Một số kết luận đến từ đọc code, không chạy, ví dụ sương sớm và Flycam.

Chưa kiểm chứng: hình ảnh 3D thật, FPS, GPU, âm thanh, thư viện tải từ CDN, điện thoại thật, Safari và Firefox. Các số hiệu năng là số đếm, không phải tốc độ khung hình.
