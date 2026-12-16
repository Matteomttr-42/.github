<div align="center">

# 42 Journey

**Projects from the 42 curriculum, written in C and Python.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Matteo%20Mattera-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/matteo-mattera-a7087241b)
[![GitHub](https://img.shields.io/badge/GitHub-Matteomttr-181717?logo=github&logoColor=white)](https://github.com/Matteomttr)
[![Email](https://img.shields.io/badge/Email-mamatter%40student.42angouleme.fr-D14836?logo=gmail&logoColor=white)](mailto:mamatter@student.42angouleme.fr)
![42 intra](https://img.shields.io/badge/42%20intra-mamatter-000000?logo=42&logoColor=white)

[About](#about) · [Contact](#contact) · [Projects](#projects) · [Roadmap](#roadmap) · [Standards](#tools-and-quality-standards) · [Usage](#usage)

</div>

---

## About

This organization gathers my work from [42 Angoulême](https://42angouleme.fr),
a peer-to-peer programming school built around project-based learning.

Each repository contains the source code, build instructions, and documentation
for one project. Projects were completed individually or in a team;
contributors are credited in each repository.

---

## Contact

| Channel | Details |
|---------|---------|
| **LinkedIn** | [Matteo Mattera](https://linkedin.com/in/matteo-mattera-a7087241b) |
| **GitHub** | [@Matteomttr](https://github.com/Matteomttr) |
| **Email** | [mamatter@student.42angouleme.fr](mailto:mamatter@student.42angouleme.fr) |
| **42 intra** | `mamatter` |

---

## Projects

### C

| Project | Description | Key Concepts | Team |
|---------|-------------|--------------|------|
| [libft](https://github.com/Matteomttr-42/libft) | Custom implementation of the C standard library | Memory management, strings, linked lists | Individual |
| [ft_printf](https://github.com/Matteomttr-42/ft_printf) | Recreation of the C `printf` function | Variadic functions, formatted output | Individual |
| [get_next_line](https://github.com/Matteomttr-42/get_next_line) | Line-by-line reading from a file descriptor | File descriptors, static variables, buffering | Individual |
| [push_swap](https://github.com/Matteomttr-42/push_swap) | Sorting with two stacks and a limited set of operations | Sorting algorithms, complexity analysis | Pair: [Quentin](https://github.com/Mavicmantor) |

### Python

| Project | Description | Key Concepts | Team |
|---------|-------------|--------------|------|
| [python_module_00](https://github.com/Matteomttr-42/python_module_00) | Introduction to Python | Core language, PEP 8 | Individual |
| [python_module_01](https://github.com/Matteomttr-42/python_module_01) | Introduction to the Python class | Core language, PEP 8 | Individual |
| [python_module_02](https://github.com/Matteomttr-42/python_module_02) | Introduction to the Python try and except | Core language, PEP 8 | Individual |
| [python_module_03](https://github.com/Matteomttr-42/python_module_03) | Introduction to the Python tuple, set, dict and list | Core language, PEP 8 | Individual |
| [python_module_04](https://github.com/Matteomttr-42/python_module_04) | Introduction to the Python open, read and write in file | Core language, PEP 8 | Individual |
| [python_module_05 bis](https://github.com/Matteomttr-42/python_module_05_bis) | 🚧 In progress... | Core language, PEP 8 | Individual |
| [python_module_06 bis](https://github.com/Matteomttr-42/python_module_06_bis) | 🚧 In progress... | Core language, PEP 8 | Individual |
| [python_module_09](https://github.com/Matteomttr-42/python_module_09) | 🚧 In progress... | Core language, PEP 8 | Individual |
| [python_module_10](https://github.com/Matteomttr-42/python_module_10) | 🚧 In progress... | Core language, PEP 8 | Individual |


### Other

| Project | Description | Key Concepts | Team |
|---------|-------------|--------------|------|
| [born2beroot](https://github.com/Matteomttr-42/born2beroot) | Introduction to create and configure a virtual machine | Bash | Individual |

---

## Tools and Quality Standards

| Area | Tools | Standard |
|------|-------|----------|
| C | `cc`, `Makefile`, `valgrind` | [Norminette](https://github.com/42School/norminette) |
| Python | Python 3, `flake8`, `mypy --strict` | PEP 8 |
| Collaboration | Git, GitHub | Branches, pull requests, code reviews |

Every project is checked against the same criteria before submission:

- **Style:** no Norminette (C) or flake8 and mypy --strict (Python) errors
- **Memory safety:** no leaks or invalid accesses, verified with `valgrind`
- **Compilation:** builds with `-Wall -Wextra -Werror`
- **Testing:** edge cases tested manually and with custom test files
- **Peer review:** evaluated by other 42 students

---

## Skills

- **Low-level programming:** pointers, dynamic memory allocation, leak detection
- **Algorithms:** sorting strategies and complexity optimization
- **Code quality:** readable code that follows strict style standards
- **Teamwork:** Git workflows, code reviews, peer evaluation
- **Debugging:** systematic testing and troubleshooting

---

## Usage

```bash
git clone https://github.com/Matteomttr-42/<project_name>.git
cd <project_name>
make    # C projects only
python3 <file_name>    # python projects only
```

Each repository includes its own README with detailed instructions.

---

<div align="center">

*42 Angoulême · [LinkedIn](https://linkedin.com/in/matteo-mattera-a7087241b)*

</div>
