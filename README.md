# Preparation Git — Materi Kolaborasi Open Source

![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Status](https://img.shields.io/badge/Status-Fork-Materi-6b7280?style=for-the-badge)

**Materi latihan Git untuk kolaborasi dan kontribusi open source.** Repository ini adalah *fork* dari materi pengajaran yang saya pakai untuk berlatih alur kerja fork, branch, commit, push, dan pull request.

> Repository ini bukan proyek aplikasi. Isinya panduan langkah demi langkah untuk memahami alur kontribusi open source dari awal.

---

## 🎯 Learning Outcome

- Memahami cara memulai kolaborasi pada repository open source.
- Memahami langkah kolaborasi dasar secara berurutan.
- Mampu mengirim perubahan lewat pull request yang rapi.

---

## ✅ Persiapan

- Git sudah terpasang. Cek: [download git](https://git-scm.com/downloads)
- `user.name` dan `user.email` sudah dikonfigurasi. Cek: [git configuration](https://git-scm.com/book/en/v2/Customizing-Git-Git-Configuration)

```bash
git config --global user.name "Nama Kamu"
git config --global user.email "email@contoh.com"
```

---

## 🚀 Alur Kerja

```text
1. Fork repository
        |
        v
2. Clone ke perangkat lokal
        |
        v
3. Buat branch baru
        |
        v
4. Tambah file, commit bertahap
        |
        v
5. Push ke branch fork
        |
        v
6. Buka Pull Request
        |
        v
7. Review dan merge
```

### Perintah utama

```bash
# Clone hasil fork
git clone <repo_url>

# Buat dan pindah ke branch baru
git checkout -b <branch_name>

# Pindahkan file ke staging area
git add <file_name>

# Commit dengan pesan konvensional
git commit -m "feat: tambah file latihan"

# Push ke branch fork
git push -u origin <branch_name>
```

---

## 📝 Praktik yang Dianjurkan

| Praktik | Alasan |
|---|---|
| Satu commit untuk satu perubahan logis | Mudah direview dan di-*revert* |
| Pesan commit format `tipe(scope): deskripsi` | Riwayat terbaca, sesuai Conventional Commits |
| Branch berumur pendek | Mengurangi konflik merge |
| Pull request kecil | Reviewer cepat, bug lebih mudah tertangkap |
| Sinkron dengan upstream sebelum PR | Menghindari konflik yang tidak perlu |

---

## 🛠️ Tech Stack & Tools

| Kategori | Teknologi / Tools |
|---|---|
| **Version Control** | Git |
| **Platform** | GitHub |
| **Konvensi** | Conventional Commits |
| **Editor** | VS Code |
| **Terminal** | Git Bash, PowerShell |

---

## 📚 Referensi

| Referensi | Tautan |
|---|:---:|
| Git Documentation | [Akses Docs](https://git-scm.com/doc) |
| Pro Git Book | [Akses](https://git-scm.com/book/en/v2) |
| Learn Git Branching (visual) | [Akses](https://learngitbranching.js.org/) |
| Conventional Commits | [Akses](https://www.conventionalcommits.org/en/v1.0.0/) |
| GitHub — Fork a repo | [Akses Docs](https://docs.github.com/en/get-started/quickstart/fork-a-repo) |
| GitHub — Creating a pull request | [Akses Docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request) |

---

## 👨‍💻 Author

**Athaulla Hafizh** — D-IV Teknik Informatika, Politeknik Negeri Malang

[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:athaullahafizh@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/athaullahafizh/)
[![Portfolio](https://img.shields.io/badge/Portfolio-111111?style=flat-square&logo=googlechrome&logoColor=white)](https://athfizh.github.io/portofolio-athaulla-hafizh/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/athfizh)

---

<div align="center">

<sub>🌿 Fork materi latihan Git — alur kontribusi open source</sub>

</div>
