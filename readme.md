# Proton utility headers

Kumpulan header C++ kecil untuk menyimpan pasangan teks, nilai bertipe, daftar parameter, dan tipe geometri. Header bisa dipakai langsung tanpa build library terpisah. Gunakan compiler dengan dukungan C++11 atau lebih baru.

## Isi repository

| Header | Isi |
| --- | --- |
| `rtparam.hpp` | `rtvar`, `rtvar::pair`, `rtvar_opt`, dan `is_number` |
| `variant.hpp` | `variant_t`, `variantlist_t`; otomatis menyertakan `vector.hpp` |
| `vector.hpp` | `vector2_t`, `vector2i_t`, `vector3_t`, dan `rect_t` |

Contoh menyertakan header:

```cpp
#include "rtparam.hpp"
#include "variant.hpp"

int main() {
    rtvar vars;
    vars.append("name|Ada");

    variant_t value(int32_t(42));
    return value.get_int32() == 42 ? 0 : 1;
}
```

## `rtvar`: kumpulan pasangan teks

`rtvar` menyimpan daftar pasangan key dan value. Format teks memakai `|` antara key dan value, serta newline antara pasangan. Sebuah key dapat memiliki beberapa bagian value.

```cpp
rtvar vars;
vars.append("name|Ada");
vars.append("position|10|20");

std::string name = vars.get("name");           // "Ada"
std::string position = vars.get("position");   // "10|20"
std::string encoded = vars.serialize();
rtvar decoded = rtvar::parse(encoded);
```

### API `rtvar`

| Fungsi | Perilaku |
| --- | --- |
| `rtvar()` | Membuat daftar kosong. |
| `rtvar(std::initializer_list<pair>)` | Membuat daftar dari pasangan yang diberikan. |
| `static rtvar parse(std::string text)` | Mem-parse baris newline-separated dengan format `key|value`. Baris kosong yang dibaca menjadi pasangan sentinel `[EMPTY]`. |
| `pair& append(std::string text)` | Mem-parse satu baris, menambahkannya, lalu mengembalikan referensi ke pasangan baru. |
| `pair& get(int index)` | Mengembalikan pasangan pada indeks. Indeks di luar rentang diarahkan ke pasangan pertama; daftar kosong tidak aman untuk dipanggil. |
| `pair* find(const std::string& key)` | Mengembalikan alamat pasangan pertama dengan key yang cocok, atau `nullptr`. Pointer bisa invalid setelah perubahan vector seperti `append` atau `remove`. |
| `std::string get(const std::string& key)` | Mengembalikan `m_value` pasangan, atau string kosong jika key tidak ditemukan. |
| `void set(const std::string& key, std::string value)` | Mengubah elemen pertama `m_values` pada pasangan yang ditemukan. Tidak menambah key yang belum ada. |
| `void remove(const std::string& key)` | Menghapus pasangan yang sama dengan pasangan pertama yang ditemukan. Kesetaraan membandingkan key dan nilai pertama. |
| `bool valid()` | `true` bila daftar tidak kosong dan pasangan pertama memiliki setidaknya satu nilai. |
| `size_t size() const` | Jumlah pasangan. |
| `std::string serialize()` | Mengubah semua pasangan menjadi baris newline-separated. |
| `bool validate_int(const std::string& key)` | Validasi integer sesuai implementasi saat ini; lihat catatan validasi di bawah. |
| `bool validate_ints(std::vector<std::string> keys)` | Memvalidasi beberapa key dengan aturan yang sama seperti `validate_int`. |
| `int get_int(const std::string& key)` | Mengonversi value memakai `atoi`; mengasumsikan key valid dan ditemukan. |
| `long long get_long(const std::string& key)` | Mengonversi value memakai `atoll`; mengasumsikan key valid dan ditemukan. |

### `rtvar::pair`

Setiap pasangan memiliki `m_key`, `m_values` (vector per bagian), dan `m_value` (gabungan bagian dengan pemisah `|`). Konstruktor default membuat pasangan kosong; konstruktor `pair(key, {values...})` menerima key dan daftar bagian nilai.

| Fungsi | Perilaku |
| --- | --- |
| `static pair parse(std::string text)` | Bagian sebelum pemisah pertama menjadi key; bagian sisanya menjadi nilai. Teks kosong menghasilkan nilai `[EMPTY]`. Teks tanpa `|` menghasilkan key tanpa nilai. |
| `std::string serialize()` | Menghasilkan key diikuti tiap elemen `m_values` yang didahului `|`. |
| `bool operator==(const pair& rhs)` | Membandingkan key dan elemen pertama dari `m_values` kedua pasangan. Pasangan tanpa nilai tidak aman dibandingkan. |

Contoh beberapa nilai:

```cpp
rtvar::pair p = rtvar::pair::parse("position|10|20");
// p.m_key == "position"
// p.m_values == {"10", "20"}
// p.m_value == "10|20"
```

`set` hanya mengubah `m_values[0]`; ia tidak memperbarui `m_value`. Karena `get(key)` membaca `m_value`, nilai hasil `get` dan hasil serialisasi dapat tidak berubah setelah `set`. Ini perilaku implementasi saat ini.

### Validasi angka dan `rtvar_opt`

`is_number(const std::string&)` mengembalikan `true` jika input tidak kosong dan karakter setelah kemungkinan tanda `-` semuanya digit desimal. Implementasi juga menganggap string `"-"` sebagai angka.

`validate_int` dan `validate_ints` saat ini mengembalikan `false` jika key tidak ditemukan **atau** jika `is_number(value)` bernilai `true`. Jadi hasilnya berlawanan dengan validasi integer yang biasanya diharapkan. Periksa perilaku ini sebelum menggunakannya; `get_int` dan `get_long` sendiri tidak memvalidasi.

`rtvar_opt` hanya menyimpan teks untuk kasus ketika parsing pasangan tidak diperlukan:

```cpp
rtvar_opt output("first line");
output.append("second line"); // menambahkan newline lalu teks
std::string text = output.get();
```

API-nya adalah konstruktor default, konstruktor dari string awal, `append(std::string)`, dan `get()` yang mengembalikan isi saat ini.

## `variant_t`: satu nilai bertipe

`variant_t` menyimpan `float`, `std::string`, `vector2_t`, `vector3_t`, `uint32_t`, `int32_t`, atau `rect_t`. Enum `vartype_t` juga mendefinisikan `TYPE_ENTITY` dan `TYPE_COMPONENT`, tetapi tidak ada setter atau payload untuk keduanya pada implementasi ini.

```cpp
variant_t count(int32_t(3));
count += variant_t(int32_t(2));

variant_t label(std::string("score"));
std::string description = label.print(); // "score"
```

### Konstruktor, setter, dan getter

Konstruktor menerima nilai `int32_t`, `uint32_t`, `float`, `std::string`, `vector2_t`, `vector3_t`, atau `rect_t`. Konstruktor `(x, y)` membuat `vector2_t`; `(x, y, z)` membuat `vector3_t`. Konstruktor copy dan assignment copy juga tersedia.

`set(...)` menerima jenis nilai yang sama, termasuk `set(const variant_t&)`, `set(float x, float y)`, dan `set(float x, float y, float z)`. Assignment `operator=` tersedia untuk copy `variant_t`, angka, string, `vector2_t`, `vector3_t`, dan `rect_t`.

Getter yang tersedia: `get_float()`, `get_int32()`, `get_uint32()`, `get_string()`, `get_vector2()`, `get_vector3()`, `get_rect()`, dan `get_type()`. `reset()` mengubah tipe menjadi `TYPE_UNUSED`.

Getter non-const numerik/geometri menginisialisasi nilai nol jika tipe masih `TYPE_UNUSED`. Getter const tidak melakukan inisialisasi. Pastikan tipe cocok sebelum membaca getter; getter tidak memeriksa kecocokan tipe. `get_string()` tidak mengubah tipe saat dipanggil.

### Operasi dan format tampilan

- `operator+=` dan `operator+` menjumlahkan dua operand hanya saat tipenya sama. String mendukung konkatenasi.
- `operator-=` dan `operator-` mengurangkan nilai bertipe sama; pengurangan string tidak mengubah nilai.
- Operasi aritmetika tidak melakukan apa-apa saat tipe operand berbeda. `rect_t` tidak ditangani oleh operator aritmetika `variant_t`.
- `operator==`/`operator!=` membandingkan tipe dan nilainya. Untuk float/geometri, perbandingan dilakukan langsung tanpa toleransi.
- `print()` mengubah nilai menjadi string. Vector dan rectangle ditampilkan sebagai komponen berlabel (`x:`, `y:`, `z:`, `w:`, `h:`); tipe kosong ditampilkan sebagai `unused`.

## `variantlist_t`: daftar parameter

Daftar memiliki tujuh slot (`C_MAX_VARIANT_LIST_PARMS`), dengan indeks 0 sampai 6. Konstruktor menerima satu sampai enam `variant_t`, atau sebuah `std::string` untuk mengisi slot 0. Untuk mengisi/mengubah slot lainnya, gunakan `get(index)` atau `operator[](index)`.

```cpp
variantlist_t args;
args[0] = variant_t(int32_t(7));
args[1] = variant_t(std::string("ok"));
args[3].set(vector2_t(10.0f, 20.0f));

std::string summary = args.print();
```

| Fungsi | Perilaku |
| --- | --- |
| `variantlist_t()` | Membuat tujuh slot bertipe `TYPE_UNUSED`. |
| `variantlist_t(const std::string&)` | Mengisi slot 0 dengan string. |
| Konstruktor dengan 1–6 `variant_t` | Mengisi slot dari indeks 0 secara berurutan. |
| `variant_t& get(int index)` / `operator[](int index)` | Mengembalikan referensi slot. Indeks tidak diperiksa; gunakan hanya 0–6. |
| `void reset()` | Mengubah semua slot menjadi `TYPE_UNUSED`. |
| `int size()` | Menghitung slot yang bukan `TYPE_UNUSED`, termasuk slot yang kosong di tengah. |
| `std::string print()` | Menghasilkan satu baris `param N: ...` per slot terpakai, atau `(none)` bila kosong. |
| `uint32_t get_mem_needed()` | Menghitung ukuran byte yang diperlukan oleh serialisasi. |
| `uint8_t* serialize_to_mem(uint32_t* size, uint8_t* data)` | Menulis ke buffer `data`, atau mengalokasikan buffer dengan `new[]` jika `data == nullptr`. Jika `size` bukan null, mengisi jumlah byte yang ditulis. |
| `bool serialize_from_mem(uint8_t* data, int* read = nullptr)` | Membaca satu daftar dari buffer. Jika diberikan, `read` berisi jumlah byte yang dibaca saat sukses, atau 0 untuk tipe yang tidak didukung. |

Array `m_variant` juga publik dan berisi ketujuh slot yang sama dengan akses melalui `get`/`operator[]`.

Contoh serialize dan deserialize:

```cpp
variantlist_t original;
original[0] = variant_t(int32_t(7));
original[1] = variant_t(std::string("ok"));

uint32_t bytes = 0;
uint8_t* buffer = original.serialize_to_mem(&bytes, nullptr);

variantlist_t copy;
int bytes_read = 0;
bool decoded = copy.serialize_from_mem(buffer, &bytes_read);
// decoded == true; bytes_read == bytes

delete[] buffer; // wajib untuk buffer yang dialokasikan serialize_to_mem
```

Format biner terdiri dari jumlah slot terpakai (1 byte), lalu tiap slot: indeks (1 byte), tipe (1 byte), dan payload. String menyimpan panjang `uint32_t` lalu byte teks. Payload numerik dan geometri disalin langsung dari representasi memori objek. `TYPE_UNUSED`, `TYPE_ENTITY`, dan `TYPE_COMPONENT` tidak ditulis.

Saat membaca, buffer harus berisi data lengkap dan valid. Fungsi tidak menerima ukuran buffer sehingga tidak dapat memeriksa apakah input terpotong atau indeks berada dalam rentang. `serialize_from_mem` juga tidak mengosongkan slot yang sudah terisi sebelumnya tetapi tidak ada di data baru. Format ini bergantung pada urutan byte dan representasi tipe mesin, jadi jangan menganggapnya portabel antar arsitektur atau stabil untuk penyimpanan jangka panjang.

## Tipe geometri

Semua tipe memiliki konstruktor default yang mengisi komponen dengan nol, konstruktor berparameter, operator `+`/`-` komponen, serta operator perbandingan `==`. `vector2i_t` juga memiliki `!=`. Operator aritmetika menerima referensi const dan mengembalikan objek baru.

| Tipe | Komponen | Operasi khusus |
| --- | --- | --- |
| `vector2_t` | `float m_x`, `float m_y` | `distance(float x, float y)` mengembalikan jarak Euclidean ke koordinat tersebut. |
| `vector2i_t` | `int m_x`, `int m_y` | Konstruktor menerima dua `int` atau dua `uint32_t`; `distance(int x, int y)` mengembalikan jarak sebagai `float`. |
| `vector3_t` | `float m_x`, `float m_y`, `float m_z` | Penjumlahan dan pengurangan komponen. |
| `rect_t` | `float m_x`, `float m_y`, `float m_w`, `float m_h` | Penjumlahan dan pengurangan posisi serta ukuran per komponen. |

```cpp
vector2_t a(3.0f, 4.0f);
vector2_t b(1.0f, 2.0f);
vector2_t sum = a + b;                   // (4, 6)
float distance = a.distance(0.0f, 0.0f); // 5

rect_t bounds(10.0f, 20.0f, 100.0f, 50.0f);
```

## Catatan penggunaan

- `rtvar::set` hanya mengubah `m_values[0]`, sementara `get` membaca `m_value`; keduanya dapat berbeda setelah `set`.
- `rtvar::pair::operator==` membaca nilai pertama, jadi membandingkan pasangan tanpa nilai tidak aman.
- `rtvar::get(index)` mengembalikan pasangan pertama untuk indeks di luar rentang, dan tidak aman pada daftar kosong. Akses indeks `variantlist_t` tidak memeriksa rentang.
- `variant_t` getter tidak memeriksa tipe aktif. Baca getter yang sesuai dengan tipe saat ini.
- `serialize_from_mem` tidak menerima panjang buffer, sementara `serialize_to_mem` mengasumsikan buffer yang diberikan cukup besar. Data dari sumber tak tepercaya perlu divalidasi sebelum diproses.
- `find` mengembalikan pointer ke elemen internal `rtvar`; operasi yang mengubah isi vector bisa membatalkan pointer tersebut.

## Optimasi yang diterapkan

- `rtvar::find` membandingkan elemen vector lewat referensi, sehingga pencarian tidak menyalin pasangan beserta string dan vector nilainya.
- `rtvar_opt::append` menambahkan newline dan teks secara berurutan tanpa membuat string gabungan sementara.
- Header menyertakan deklarasi standar yang dipakai langsung. `is_number` dibuat `inline` agar aman didefinisikan oleh beberapa translation unit.

Tidak ada benchmark yang disertakan; dampak waktu eksekusi bergantung pada ukuran data dan pola pemanggilan.
