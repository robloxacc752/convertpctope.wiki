<html>
<body>
<!--StartFragment--><html><head></head><body><h1>HƯỚNG DẪN SỬ DỤNG CHI TIẾT – Python Converter v2.3.0</h1>
<p><strong>Mục đích:</strong> Chuyển đổi Java Resource Pack sang Bedrock Edition, hỗ trợ ItemsAdder (contents + storage), tự động kiểm tra và sửa lỗi pack.</p>
<hr>
<h2>1. CÀI ĐẶT</h2>
<h3>1.1. Cài Python</h3>
<ul>
<li>Tải Python 3.8+ từ <a href="https://python.org/">python.org</a></li>
<li><strong>Quan trọng:</strong> Trong quá trình cài, chọn <strong>"Add Python to PATH"</strong></li>
</ul>
<h3>1.2. Cài thư viện</h3>
<p>Mở <strong>Command Prompt</strong> hoặc <strong>PowerShell</strong> và chạy:</p>
<pre><code class="language-bash">python -m pip install pyyaml pillow
</code></pre>
<p>Hoặc:</p>
<pre><code class="language-bash">pip install pyyaml pillow
</code></pre>
<h3>1.3. Kiểm tra cài đặt</h3>
<pre><code class="language-bash">python -c "import yaml, PIL; print('✅ Thành công')"
</code></pre>
<p>Nếu không có lỗi, bạn đã sẵn sàng.</p>
<hr>
<h2>2. CHUẨN BỊ DỮ LIỆU</h2>
<h3>2.1. Java Resource Pack thông thường</h3>
<p>Thư mục pack cần có cấu trúc tối thiểu:</p>
<pre><code>MyPack/
├── pack.mcmeta
├── pack.png              (không bắt buộc)
└── assets/
    └── minecraft/
        ├── models/item/          # file .json (overrides)
        ├── textures/item/        # texture .png
        ├── textures/models/armor/ # armor layer
        └── sounds.json           # nếu có
</code></pre>
<h3>2.2. Tích hợp ItemsAdder (nếu dùng)</h3>
<p>Bạn cần có thư mục <code>contents</code> của ItemsAdder (thường nằm trong <code>plugins/ItemsAdder/contents</code>). Cấu trúc bên trong:</p>
<pre><code>contents/
└── ten_namespace/                # ví dụ: "my_items"
    ├── configs/                  # file .yml (items, blocks, fonts, cosmetics)
    │   ├── items.yml
    │   ├── blocks.yml
    │   └── fonts.yml
    └── resourcepack/
        └── assets/
            └── ten_namespace/    # cùng tên namespace
                ├── textures/items/
                ├── textures/blocks/
                ├── textures/font/
                └── models/
</code></pre>
<blockquote>
<p><strong>Lưu ý:</strong> Nếu có thư mục <code>storage</code> (chứa font images bổ sung), bạn cũng có thể cung cấp đường dẫn.</p>
</blockquote>
<hr>
<h2>3. CHẠY CONVERTER</h2>
<h3>3.1. Chế độ tương tác (khuyến nghị)</h3>
<pre><code class="language-bash">python converter.py
</code></pre>
<p>Lần lượt nhập:</p>
<ol>
<li>
<p><strong>Đường dẫn Java Resource Pack</strong>
Ví dụ: <code>C:\Users\Admin\Desktop\MyPack</code> hoặc <code>./MyPack</code></p>
</li>
<li>
<p><strong>Đường dẫn output</strong>
Mặc định: <code>./bedrock_packs_v2</code> – nơi tạo thư mục pack Bedrock.</p>
</li>
<li>
<p><strong>Tên pack</strong>
Không dấu cách, ví dụ: <code>my_awesome_pack</code></p>
</li>
<li>
<p><strong>Đường dẫn đến thư mục <code>contents</code> của ItemsAdder</strong></p>
<ul>
<li>Nếu có: nhập đường dẫn tuyệt đối (ví dụ <code>C:\server\plugins\ItemsAdder\contents</code>). Script sẽ kiểm tra cấu trúc và yêu cầu nhập lại nếu sai.</li>
<li>Nếu không: nhấn <strong>Enter</strong> để bỏ qua.</li>
</ul>
</li>
<li>
<p><strong>Đường dẫn đến thư mục <code>storage</code></strong> (tùy chọn)
Nhập hoặc để trống.</p>
</li>
</ol>
<p>Sau đó, bạn sẽ được hỏi các tùy chọn nâng cao (mapping V3/V4, animation, cosmetics, log chi tiết). Trả lời bằng số hoặc <code>Y/N</code>.</p>
<h3>3.2. Chế độ dòng lệnh (batch)</h3>
<pre><code class="language-bash">python converter.py "D:\MyPack" "./bedrock_output" "pack_name"
</code></pre>
<p>Ba tham số đầu tiên, các tham số còn lại (<code>contents</code>, <code>storage</code>) sẽ không được hỏi – bạn phải sửa trực tiếp trong script hoặc dùng chế độ tương tác.</p>
<hr>
<h2>4. GIẢI THÍCH CÁC TÙY CHỌN</h2>

Tùy chọn | Giá trị | Ý nghĩa
-- | -- | --
GeyserMC Mappings | V3 / V4 | V3 ổn định; V4 thử nghiệm, hỗ trợ components, NBT.
Animation frames | Y / N | Bật/tạo flipbook_textures.json từ file .png.mcmeta.
Cosmetics | Y / N | Chuyển mũ, wings, particle từ ItemsAdder sang attachables.
Log chi tiết | Y / N | In thông tin từng file, mỗi bước nhỏ.


<hr>
<h2>5. KẾT QUẢ ĐẦU RA</h2>
<p>Sau khi chạy thành công, thư mục output sẽ có cấu trúc:</p>
<pre><code>bedrock_packs_v2/
└── my_awesome_pack/
    ├── manifest.json              # Bedrock pack metadata
    ├── custom_mappings.json       # GeyserMC mappings (V3 hoặc V4)
    ├── blocks.json                # Định nghĩa block custom
    ├── sound_definitions.json     # Âm thanh
    ├── attachables/               # File .json cho armor, weapons, cosmetics
    ├── textures/
    │   ├── items/                 # Textures item
    │   ├── blocks/                # Textures block
    │   └── font/                  # Font/emoji PNG
    ├── sounds/                    # Các file .ogg
    ├── font/                      # Định nghĩa font Bedrock
    └── CONVERSION_REPORT.txt      # Báo cáo tóm tắt
</code></pre>
<hr>
<h2>6. KIỂM TRA VÀ SỬA LỖI TỰ ĐỘNG</h2>
<p>Trong quá trình chạy, <code>PackValidator</code> sẽ tự động:</p>
<ul>
<li>Tạo thư mục <code>assets/minecraft</code> nếu thiếu.</li>
<li>Tạo <code>pack.mcmeta</code> mặc định với <code>pack_format: 15</code> (phù hợp Java 1.21).</li>
<li>Sửa đường dẫn texture trong các file <code>.json</code> – thêm đuôi <code>.png</code> nếu quên.</li>
<li>Xóa các thư mục rỗng.</li>
<li>Phát hiện file JSON lỗi cú pháp → tạo bản sao <code>.bak</code> và báo lỗi.</li>
</ul>
<p>Tất cả các thay đổi đều được ghi lại trong log.</p>
<hr>
<h2>7. TRIỂN KHAI LÊN GEYSERMC</h2>
<ol>
<li>
<p>Copy toàn bộ thư mục pack (ví dụ <code>my_awesome_pack</code>) vào thư mục <code>plugins/Geyser-Spigot/packs/</code> trên máy chủ Minecraft.</p>
</li>
<li>
<p>Reload Geyser bằng lệnh trong console server:</p>
<pre><code>/geyser reload
</code></pre>
</li>
<li>
<p>Kết nối từ Bedrock client (phone, PC Windows 10/11, console). Pack sẽ tự động tải về lần đầu kết nối.</p>
</li>
<li>
<p>Kiểm tra log Geyser để chắc chắn không có lỗi:</p>
<pre><code>[Geyser] Loading custom resource pack: my_awesome_pack
[Geyser] Loaded 45 custom mappings.
</code></pre>
</li>
</ol>
<hr>
<h2>8. XỬ LÝ SỰ CỐ</h2>
<h3><code>pip</code> không được nhận diện</h3>
<p><strong>Nguyên nhân:</strong> Python chưa được thêm vào PATH.</p>
<p><strong>Khắc phục:</strong> Dùng <code>python -m pip install ...</code> hoặc cài lại Python, chọn "Add to PATH".</p>
<h3><code>KeyError: 'items'</code> hoặc <code>KeyError: 'blocks'</code></h3>
<p><strong>Nguyên nhân:</strong> Phiên bản script cũ (trước 2.3.0) không xử lý dict ItemsAdder đúng.</p>
<p><strong>Khắc phục:</strong> Tải lại script phiên bản 2.3.0 từ repository.</p>
<h3>Không tìm thấy contents hợp lệ</h3>
<p><strong>Nguyên nhân:</strong> Đường dẫn đến <code>contents</code> không tồn tại hoặc thiếu thư mục <code>resourcepack/assets</code> bên trong namespace.</p>
<p><strong>Khắc phục:</strong> Kiểm tra lại đường dẫn. Ví dụ đúng: <code>C:\server\plugins\ItemsAdder\contents</code> – bên trong phải có thư mục con chứa <code>resourcepack</code>.</p>
<h3>Pack Bedrock không load trong Geyser</h3>
<p><strong>Nguyên nhân:</strong> <code>manifest.json</code> lỗi (thiếu UUID, sai format), hoặc thư mục pack không được đặt đúng chỗ.</p>
<p><strong>Khắc phục:</strong> Xóa thư mục pack cũ trong <code>packs/</code>, chạy lại converter. Nếu vẫn lỗi, mở <code>manifest.json</code> kiểm tra cú pháp JSON.</p>
<h3>Font bị lệch, icon không hiển thị</h3>
<p><strong>Nguyên nhân:</strong> Không có cấu hình glyph chính xác (do thiếu file font config từ ItemsAdder hoặc Pillow không hoạt động).</p>
<p><strong>Khắc phục:</strong> Cài Pillow (<code>pip install pillow</code>) và chạy lại – script sẽ tự động quét glyph. Nếu vẫn lỗi, chỉnh sửa thủ công file <code>font/*.json</code> trong Bedrock pack.</p>
<h3>Lỗi YAML khi parse ItemsAdder</h3>
<p><strong>Nguyên nhân:</strong> File <code>.yml</code> trong <code>configs/</code> bị sai cú pháp (thiếu dấu cách, sai indent).</p>
<p><strong>Khắc phục:</strong> Mở file bằng editor hỗ trợ YAML (VS Code, Notepad++) và sửa lỗi.</p>
<hr>
<h2>9. CÂU HỎI THƯỜNG GẶP</h2>
<p><strong>Hỏi: Tôi có cần ItemsAdder không?</strong></p>
<p>Không. Script vẫn hoạt động với Java pack thuần túy. ItemsAdder chỉ là tính năng bổ sung.</p>
<p><strong>Hỏi: Tại sao pack output lại có thư mục <code>font/</code> và <code>textures/font/</code>?</strong></p>
<p>Bedrock cần cả font texture (<code>.png</code>) và định nghĩa glyph (<code>.json</code>). <code>textures/font/</code> chứa ảnh, <code>font/</code> chứa file cấu hình.</p>
<p><strong>Hỏi: Làm sao để chạy nhiều pack cùng lúc?</strong></p>
<p>Viết script batch (<code>.bat</code> hoặc <code>.sh</code>) lặp lại lệnh <code>python converter.py</code> với các tham số khác nhau. Hoặc dùng chế độ dòng lệnh.</p>
<p><strong>Hỏi: Có hỗ trợ 3D model từ ModelEngine không?</strong></p>
<p>Phiên bản Python 2.3.0 hỗ trợ cơ bản (parse entity, tạo geometry/animations). Để đầy đủ, cần mở rộng thêm.</p>
<hr>
<h2>10. LIÊN HỆ &amp; HỖ TRỢ</h2>
<ul>
<li><strong>GitHub Issues:</strong> https://github.com/your-repo/mc-converter-python/issues</li>
<li><strong>Email:</strong> support@example.com</li>
<li><strong>Wiki ItemsAdder:</strong> http://thunder.pikamc.vn:25164/wiki/#itemsadder</li>
</ul></body></html><!--EndFragment-->
</body>
</html># HƯỚNG DẪN SỬ DỤNG CHI TIẾT – Python Converter v2.3.0

**Mục đích:** Chuyển đổi Java Resource Pack sang Bedrock Edition, hỗ trợ ItemsAdder (contents + storage), tự động kiểm tra và sửa lỗi pack.

---

## 1. CÀI ĐẶT

### 1.1. Cài Python

- Tải Python 3.8+ từ [[python.org](https://python.org/)](https://python.org)
- **Quan trọng:** Trong quá trình cài, chọn **"Add Python to PATH"**

### 1.2. Cài thư viện

Mở **Command Prompt** hoặc **PowerShell** và chạy:

```bash
python -m pip install pyyaml pillow
```

Hoặc:

```bash
pip install pyyaml pillow
```

### 1.3. Kiểm tra cài đặt

```bash
python -c "import yaml, PIL; print('✅ Thành công')"
```

Nếu không có lỗi, bạn đã sẵn sàng.

---

## 2. CHUẨN BỊ DỮ LIỆU

### 2.1. Java Resource Pack thông thường

Thư mục pack cần có cấu trúc tối thiểu:

```
MyPack/
├── pack.mcmeta
├── pack.png              (không bắt buộc)
└── assets/
    └── minecraft/
        ├── models/item/          # file .json (overrides)
        ├── textures/item/        # texture .png
        ├── textures/models/armor/ # armor layer
        └── sounds.json           # nếu có
```

### 2.2. Tích hợp ItemsAdder (nếu dùng)

Bạn cần có thư mục `contents` của ItemsAdder (thường nằm trong `plugins/ItemsAdder/contents`). Cấu trúc bên trong:

```
contents/
└── ten_namespace/                # ví dụ: "my_items"
    ├── configs/                  # file .yml (items, blocks, fonts, cosmetics)
    │   ├── items.yml
    │   ├── blocks.yml
    │   └── fonts.yml
    └── resourcepack/
        └── assets/
            └── ten_namespace/    # cùng tên namespace
                ├── textures/items/
                ├── textures/blocks/
                ├── textures/font/
                └── models/
```

> **Lưu ý:** Nếu có thư mục `storage` (chứa font images bổ sung), bạn cũng có thể cung cấp đường dẫn.

---

## 3. CHẠY CONVERTER

### 3.1. Chế độ tương tác (khuyến nghị)

```bash
python converter.py
```

Lần lượt nhập:

1. **Đường dẫn Java Resource Pack**
   Ví dụ: `C:\Users\Admin\Desktop\MyPack` hoặc `./MyPack`

2. **Đường dẫn output**
   Mặc định: `./bedrock_packs_v2` – nơi tạo thư mục pack Bedrock.

3. **Tên pack**
   Không dấu cách, ví dụ: `my_awesome_pack`

4. **Đường dẫn đến thư mục `contents` của ItemsAdder**
   - Nếu có: nhập đường dẫn tuyệt đối (ví dụ `C:\server\plugins\ItemsAdder\contents`). Script sẽ kiểm tra cấu trúc và yêu cầu nhập lại nếu sai.
   - Nếu không: nhấn **Enter** để bỏ qua.

5. **Đường dẫn đến thư mục `storage`** (tùy chọn)
   Nhập hoặc để trống.

Sau đó, bạn sẽ được hỏi các tùy chọn nâng cao (mapping V3/V4, animation, cosmetics, log chi tiết). Trả lời bằng số hoặc `Y/N`.

### 3.2. Chế độ dòng lệnh (batch)

```bash
python converter.py "D:\MyPack" "./bedrock_output" "pack_name"
```

Ba tham số đầu tiên, các tham số còn lại (`contents`, `storage`) sẽ không được hỏi – bạn phải sửa trực tiếp trong script hoặc dùng chế độ tương tác.

---

## 4. GIẢI THÍCH CÁC TÙY CHỌN

| Tùy chọn | Giá trị | Ý nghĩa |
|---|---|---|
| GeyserMC Mappings | V3 / V4 | V3 ổn định; V4 thử nghiệm, hỗ trợ components, NBT. |
| Animation frames | Y / N | Bật/tạo `flipbook_textures.json` từ file `.png.mcmeta`. |
| Cosmetics | Y / N | Chuyển mũ, wings, particle từ ItemsAdder sang attachables. |
| Log chi tiết | Y / N | In thông tin từng file, mỗi bước nhỏ. |

---

## 5. KẾT QUẢ ĐẦU RA

Sau khi chạy thành công, thư mục output sẽ có cấu trúc:

```
bedrock_packs_v2/
└── my_awesome_pack/
    ├── manifest.json              # Bedrock pack metadata
    ├── custom_mappings.json       # GeyserMC mappings (V3 hoặc V4)
    ├── blocks.json                # Định nghĩa block custom
    ├── sound_definitions.json     # Âm thanh
    ├── attachables/               # File .json cho armor, weapons, cosmetics
    ├── textures/
    │   ├── items/                 # Textures item
    │   ├── blocks/                # Textures block
    │   └── font/                  # Font/emoji PNG
    ├── sounds/                    # Các file .ogg
    ├── font/                      # Định nghĩa font Bedrock
    └── CONVERSION_REPORT.txt      # Báo cáo tóm tắt
```

---

## 6. KIỂM TRA VÀ SỬA LỖI TỰ ĐỘNG

Trong quá trình chạy, `PackValidator` sẽ tự động:

- Tạo thư mục `assets/minecraft` nếu thiếu.
- Tạo `pack.mcmeta` mặc định với `pack_format: 15` (phù hợp Java 1.21).
- Sửa đường dẫn texture trong các file `.json` – thêm đuôi `.png` nếu quên.
- Xóa các thư mục rỗng.
- Phát hiện file JSON lỗi cú pháp → tạo bản sao `.bak` và báo lỗi.

Tất cả các thay đổi đều được ghi lại trong log.

---

## 7. TRIỂN KHAI LÊN GEYSERMC

1. Copy toàn bộ thư mục pack (ví dụ `my_awesome_pack`) vào thư mục `plugins/Geyser-Spigot/packs/` trên máy chủ Minecraft.

2. Reload Geyser bằng lệnh trong console server:
   ```
   /geyser reload
   ```

3. Kết nối từ Bedrock client (phone, PC Windows 10/11, console). Pack sẽ tự động tải về lần đầu kết nối.

4. Kiểm tra log Geyser để chắc chắn không có lỗi:
   ```
   [Geyser] Loading custom resource pack: my_awesome_pack
   [Geyser] Loaded 45 custom mappings.
   ```

---

## 8. XỬ LÝ SỰ CỐ

### `pip` không được nhận diện

**Nguyên nhân:** Python chưa được thêm vào PATH.

**Khắc phục:** Dùng `python -m pip install ...` hoặc cài lại Python, chọn "Add to PATH".

### `KeyError: 'items'` hoặc `KeyError: 'blocks'`

**Nguyên nhân:** Phiên bản script cũ (trước 2.3.0) không xử lý dict ItemsAdder đúng.

**Khắc phục:** Tải lại script phiên bản 2.3.0 từ repository.

### Không tìm thấy contents hợp lệ

**Nguyên nhân:** Đường dẫn đến `contents` không tồn tại hoặc thiếu thư mục `resourcepack/assets` bên trong namespace.

**Khắc phục:** Kiểm tra lại đường dẫn. Ví dụ đúng: `C:\server\plugins\ItemsAdder\contents` – bên trong phải có thư mục con chứa `resourcepack`.

### Pack Bedrock không load trong Geyser

**Nguyên nhân:** `manifest.json` lỗi (thiếu UUID, sai format), hoặc thư mục pack không được đặt đúng chỗ.

**Khắc phục:** Xóa thư mục pack cũ trong `packs/`, chạy lại converter. Nếu vẫn lỗi, mở `manifest.json` kiểm tra cú pháp JSON.

### Font bị lệch, icon không hiển thị

**Nguyên nhân:** Không có cấu hình glyph chính xác (do thiếu file font config từ ItemsAdder hoặc Pillow không hoạt động).

**Khắc phục:** Cài Pillow (`pip install pillow`) và chạy lại – script sẽ tự động quét glyph. Nếu vẫn lỗi, chỉnh sửa thủ công file `font/*.json` trong Bedrock pack.

### Lỗi YAML khi parse ItemsAdder

**Nguyên nhân:** File `.yml` trong `configs/` bị sai cú pháp (thiếu dấu cách, sai indent).

**Khắc phục:** Mở file bằng editor hỗ trợ YAML (VS Code, Notepad++) và sửa lỗi.

---

## 9. CÂU HỎI THƯỜNG GẶP

**Hỏi: Tôi có cần ItemsAdder không?**

Không. Script vẫn hoạt động với Java pack thuần túy. ItemsAdder chỉ là tính năng bổ sung.

**Hỏi: Tại sao pack output lại có thư mục `font/` và `textures/font/`?**

Bedrock cần cả font texture (`.png`) và định nghĩa glyph (`.json`). `textures/font/` chứa ảnh, `font/` chứa file cấu hình.

**Hỏi: Làm sao để chạy nhiều pack cùng lúc?**

Viết script batch (`.bat` hoặc `.sh`) lặp lại lệnh `python converter.py` với các tham số khác nhau. Hoặc dùng chế độ dòng lệnh.

**Hỏi: Có hỗ trợ 3D model từ ModelEngine không?**

Phiên bản Python 2.3.0 hỗ trợ cơ bản (parse entity, tạo geometry/animations). Để đầy đủ, cần mở rộng thêm.

---

## 10. LIÊN HỆ & HỖ TRỢ

- **GitHub Issues:** https://github.com/your-repo/mc-converter-python/issues
- **Email:** support@example.com
- **Wiki ItemsAdder:** http://thunder.pikamc.vn:25164/wiki/#itemsadder