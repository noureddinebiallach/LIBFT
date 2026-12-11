*This project has been created as part of the 42 curriculum by nbiallac.*

# Libft

## Description

**Libft** is the first project of the 42 curriculum. The goal is to build your own C library, `libft.a`, a collection of general-purpose functions that will be reused in later school projects.

The project helps you understand how standard C functions work by reimplementing them yourself, and gives you a reusable toolbox of string, memory, output and linked-list utilities.

### Library overview

The library is split into three parts, as described in the subject.

**Part 1: Libc functions** (same prototypes and behavior as the originals, prefixed with `ft_`)

| Category | Functions |
|---|---|
| Character checks / conversion | `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower` |
| String functions | `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_atoi` |
| Memory functions | `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp` |
| Allocation (uses `malloc`) | `ft_calloc`, `ft_strdup` |

**Part 2: Additional functions**

| Function | Purpose |
|---|---|
| `ft_substr` | Returns a substring of a string (allocated) |
| `ft_strjoin` | Concatenates two strings into a new one |
| `ft_strtrim` | Removes a set of characters from both ends of a string |
| `ft_split` | Splits a string into a NULL-terminated array using a delimiter character |
| `ft_itoa` | Converts an integer (including negatives) to a string |
| `ft_strmapi` | Applies a function (index, char) to each character, building a new string |
| `ft_striteri` | Applies a function (index, char address) to each character in place |
| `ft_putchar_fd` | Writes a character to a file descriptor |
| `ft_putstr_fd` | Writes a string to a file descriptor |
| `ft_putendl_fd` | Writes a string followed by a newline to a file descriptor |
| `ft_putnbr_fd` | Writes an integer to a file descriptor |

**Part 3: Linked list** (uses the `t_list` structure declared in `libft.h`)

```c
typedef struct s_list
{
	void			*content;
	struct s_list	*next;
}	t_list;
```

| Function | Purpose |
|---|---|
| `ft_lstnew` | Creates a new node |
| `ft_lstadd_front` | Adds a node at the beginning of the list |
| `ft_lstadd_back` | Adds a node at the end of the list |
| `ft_lstsize` | Counts the nodes in the list |
| `ft_lstlast` | Returns the last node |
| `ft_lstdelone` | Frees one node's content (with `del`) and the node itself |
| `ft_lstclear` | Frees a node and all its successors, then sets the list pointer to NULL |
| `ft_lstiter` | Applies a function to the content of each node |
| `ft_lstmap` | Builds a new list from the results of a function applied to each node's content |

### Technical constraints

- Written in C, following the 42 Norm.
- No global variables; helper functions are declared `static`.
- Compiled with `cc -Wall -Wextra -Werror`.
- The library is built with `ar` (`libtool` is forbidden) and `libft.a` is created at the root of the repository.
- No memory leaks, and no unexpected crashes (except undefined behavior).

## Instructions

### Compilation

From the root of the repository:

```sh
make          # builds libft.a
make clean    # removes object files
make fclean   # removes object files and libft.a
make re       # fclean + all
```

The Makefile provides the rules `$(NAME)`, `all`, `clean`, `fclean` and `re`, and does not relink unnecessarily.

### Usage

Include the header in your code:

```c
#include "libft.h"
```

Then compile your program against the library:

```sh
cc -Wall -Wextra -Werror main.c libft.a -o my_program
```

### Repository layout

All files are at the root of the repository:

```
.
├── Makefile
├── libft.h
├── ft_*.c
└── README.md
```

## Resources

### References

- `man` pages for each reimplemented function (e.g. `man 3 strlen`, `man 3 memmove`, `man 3 strlcpy`)
- [The C Programming Language](https://en.wikipedia.org/wiki/The_C_Programming_Language), Kernighan & Ritchie
- [GNU C Library documentation](https://www.gnu.org/software/libc/manual/)
- [GNU Make manual](https://www.gnu.org/software/make/manual/)
- `ar(1)` man page (static library creation)
- The 42 Norm (official school coding standard)

### Use of AI

- **Understanding concepts:** it helped the author understand the ideas behind the project.