<div align="center">

# 42 Journey

**C, Python and system administration projects from the 42 curriculum**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Matteo%20Mattera-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/matteo-mattera-a7087241b)
[![GitHub](https://img.shields.io/badge/GitHub-Matteomttr-181717?logo=github&logoColor=white)](https://github.com/Matteomttr)
[![Email](https://img.shields.io/badge/Email-mamatter%40student.42angouleme.fr-D14836?logo=gmail&logoColor=white)](mailto:mamatter@student.42angouleme.fr)
![42 intra](https://img.shields.io/badge/42%20intra-mamatter-000000?logo=42&logoColor=white)

[About](#about) · [Projects](#projects) · [Skills](#skills) · [Standards](#tools-and-quality-standards) · [Usage](#usage) · [Contact](#contact)

</div>

---

## About

This organization gathers my work from [42 Angoulême](https://42angouleme.fr), a peer-to-peer programming school built around project-based learning.

Each repository contains the source code, build instructions and documentation for one project. Projects were completed individually or in a team, and contributors are credited in each repository.

| Area | Repositories | Main focus |
|:-----|:------------:|:-----------|
| [C](#c) | 4 | Low-level programming and algorithms |
| [Python](#python) | 9 | Core language and good practices |
| [System Administration](#system-administration) | 1 | Virtual machine setup |

---

## Projects

### C

| Project | Description | Key concepts | Team | Status |
|:--------|:------------|:-------------|:-----|:------:|
| [**libft**](https://github.com/Matteomttr-42/libft) | Custom implementation of the C standard library | Memory management, strings, linked lists | Individual | ✅ |
| [**ft_printf**](https://github.com/Matteomttr-42/ft_printf) | Recreation of the C `printf` function | Variadic functions, formatted output | Individual | ✅ |
| [**get_next_line**](https://github.com/Matteomttr-42/get_next_line) | Line-by-line reading from a file descriptor | File descriptors, static variables, buffering | Individual | ✅ |
| [**push_swap**](https://github.com/Matteomttr-42/push_swap) | Sorting with two stacks and a limited set of operations | Sorting algorithms, complexity analysis | Pair: [Quentin](https://github.com/Mavicmantor) | ✅ |

### Python

| Project | Description | Key concepts | Team | Status |
|:--------|:------------|:-------------|:-----|:------:|
| [**python_module_00**](https://github.com/Matteomttr-42/python_module_00) | Introduction to Python | Core language, PEP 8 | Individual | ✅ |
| [**python_module_01**](https://github.com/Matteomttr-42/python_module_01) | Introduction to Python classes | Core language, PEP 8 | Individual | ✅ |
| [**python_module_02**](https://github.com/Matteomttr-42/python_module_02) | Introduction to `try` and `except` | Core language, PEP 8 | Individual | ✅ |
| [**python_module_03**](https://github.com/Matteomttr-42/python_module_03) | Introduction to tuples, sets, dictionaries and lists | Core language, PEP 8 | Individual | ✅ |
| [**python_module_04**](https://github.com/Matteomttr-42/python_module_04) | Introduction to opening, reading and writing files | Core language, PEP 8 | Individual | ✅ |
| [**python_module_05_bis**](https://github.com/Matteomttr-42/python_module_05_bis) | Module 05 | Core language, PEP 8 | Individual | 🚧 |
| [**python_module_06_bis**](https://github.com/Matteomttr-42/python_module_06_bis) | Module 06 | Core language, PEP 8 | Individual | 🚧 |
| [**python_module_09**](https://github.com/Matteomttr-42/python_module_09) | Module 09 | Core language, PEP 8 | Individual | 🚧 |
| [**python_module_10**](https://github.com/Matteomttr-42/python_module_10) | Module 10 | Core language, PEP 8 | Individual | 🚧 |

### System Administration

| Project | Description | Key concepts | Team | Status |
|:--------|:------------|:-------------|:-----|:------:|
| [**born2beroot**](https://github.com/Matteomttr-42/born2beroot) | Introduction to creating and configuring a virtual machine | Virtualization, Bash | Individual | ✅ |

✅ Completed · 🚧 In progress

---

## Skills

| Domain | Details |
|:-------|:--------|
| **Low-level programming** | Pointers, dynamic memory allocation, leak detection |
| **Algorithms** | Sorting strategies and complexity optimization |
| **Code quality** | Readable code that follows strict style standards |
| **Teamwork** | Git workflows, code reviews, peer evaluation |
| **Debugging** | Systematic testing and troubleshooting |

---

## Tools and Quality Standards

| Area | Tools | Standard |
|:-----|:------|:---------|
| **C** | `cc`, `Makefile`, `valgrind` | [Norminette](https://github.com/42School/norminette) |
| **Python** | Python 3, `flake8`, `mypy --strict` | PEP 8 |
| **Collaboration** | Git, GitHub | Branches, pull requests, code reviews |

Every project is checked before submission:

| Criterion | Requirement |
|:----------|:------------|
| **Style** | No errors from Norminette (C), `flake8` or `mypy --strict` (Python) |
| **Memory safety** (C) | No leaks or invalid accesses, verified with `valgrind` |
| **Compilation** (C) | Builds with `-Wall -Wextra -Werror` |
| **Testing** | Edge cases tested manually and with custom test files |
| **Peer review** | Evaluation by other 42 students |

---

## Usage

Clone a repository:

```bash
git clone https://github.com/Matteomttr-42/<project_name>.git
cd <project_name>
```

Then run the command for its language:

```bash
make                      # C projects
python3 <file_name>.py    # Python projects
```

Each repository includes its own README with detailed instructions.

---

## Contact

| Channel | Details |
|:--------|:--------|
| **LinkedIn** | [Matteo Mattera](https://linkedin.com/in/matteo-mattera-a7087241b) |
| **GitHub** | [@Matteomttr](https://github.com/Matteomttr) |
| **Email** | [mamatter@student.42angouleme.fr](mailto:mamatter@student.42angouleme.fr) |
| **42 intra** | `mamatter` |

---

<div align="center">

*42 Angoulême · [LinkedIn](https://linkedin.com/in/matteo-mattera-a7087241b)*

</div>
