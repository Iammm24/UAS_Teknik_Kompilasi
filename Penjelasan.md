# PENJELASAN IMPLEMENTASI MINI COMPILER IF-ELSE

## Pendahuluan

Compiler merupakan perangkat lunak yang bertugas menerjemahkan kode sumber (source code) menjadi bentuk lain yang dapat diproses lebih lanjut oleh komputer. Dalam tugas ini dibuat sebuah simulasi sederhana proses compiler menggunakan bahasa Python dengan konstruksi **If-Else**.

Program tidak bertujuan menjadi compiler yang lengkap, tetapi untuk menggambarkan tahapan dasar yang umum dilakukan oleh compiler.

---

# Konstruksi yang Dipilih

Konstruksi yang digunakan adalah **Percabangan (If-Else)**.

Contoh source code:

```text
if ( nilai >= 75 ) { status = 1 } else { status = 0 }
```

---

# Grammar (BNF)

Grammar sederhana yang digunakan adalah sebagai berikut.

```bnf
<if_stmt> ::= "if" "(" <condition> ")" "{" <statement> "}" "else" "{" <statement> "}"

<condition> ::= <identifier> <operator> <number>

<operator> ::= ">" | "<" | ">=" | "<=" | "==" | "!="

<statement> ::= <identifier> "=" <number>
```

Grammar tersebut digunakan sebagai acuan dalam proses pengecekan struktur program.

---

# Analisis Leksikal

Tahap pertama adalah analisis leksikal. Pada tahap ini source code dipecah menjadi token-token menggunakan Regular Expression (Regex).

Contoh token yang dihasilkan:

```text
['if', '(', 'nilai', '>=', '75', ')', '{', 'status', '=', '1', '}', 'else', '{', 'status', '=', '0', '}']
```

Token inilah yang kemudian diproses pada tahap berikutnya.

---

# Analisis Sintaksis

Tahap analisis sintaksis bertujuan memeriksa apakah susunan token telah sesuai dengan aturan grammar yang ditentukan.

Pada implementasi ini dilakukan pengecekan sederhana terhadap keberadaan struktur **if** dan **else**. Jika struktur tersebut tidak ditemukan, maka program akan menghasilkan kesalahan sintaks (Syntax Error).

---

# Abstract Syntax Tree (AST)

Setelah sintaks dinyatakan benar, program membangun Abstract Syntax Tree (AST) sebagai representasi struktur logika program.

Representasi AST yang dihasilkan:

```text
If Statement
    Condition
        Variable : nilai
        Operator : >=
        Value : 75
    Then
        Assignment : status = 1
    Else
        Assignment : status = 0
```

AST mempermudah compiler dalam memahami hubungan antar bagian program sebelum masuk ke tahap berikutnya.

---

# Analisis Semantik

Tahap semantik melakukan pemeriksaan terhadap identifier yang ditemukan pada source code.

Setiap variabel yang dikenali akan dicatat ke dalam **Symbol Table** beserta tipe datanya.

Contoh Symbol Table:

```text
{
    'nilai': 'int',
    'status': 'int'
}
```

Dengan adanya Symbol Table, compiler dapat mengenali variabel yang digunakan selama proses kompilasi.

---

# Three Address Code (TAC)

Tahap akhir adalah menghasilkan Three Address Code (TAC) sebagai bentuk representasi kode antara.

Hasil TAC yang diperoleh:

```text
ifFalse nilai >= 75 goto L1
status = 1
goto L2
L1:
status = 0
L2:
```

Representasi TAC membuat proses penerjemahan menuju kode mesin menjadi lebih sederhana dan terstruktur.

---

# Kesimpulan

Implementasi yang dibuat telah berhasil mensimulasikan tahapan dasar proses kompilasi untuk konstruksi percabangan **If-Else**. Tahapan yang berhasil diterapkan meliputi analisis leksikal, analisis sintaksis, pembentukan AST, analisis semantik, dan pembuatan Three Address Code (TAC).

Meskipun implementasi ini masih sederhana, program sudah mampu memberikan gambaran mengenai alur kerja compiler dalam memproses sebuah source code.
