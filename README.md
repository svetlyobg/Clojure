# Clojure

![License](https://img.shields.io/github/license/svetlyobg/Clojure)
![GitHub repo size](https://img.shields.io/github/repo-size/svetlyobg/Clojure)
![GitHub top language](https://img.shields.io/github/languages/top/svetlyobg/Clojure)
![GitHub language count](https://img.shields.io/github/languages/count/svetlyobg/Clojure)
![GitHub pull requests](https://img.shields.io/github/issues-pr/svetlyobg/Clojure)
![GitHub issues](https://img.shields.io/github/issues/svetlyobg/Clojure)
![Twitter Follow](https://img.shields.io/twitter/follow/svkosev?style=social)

[Български](#български) · [English](#english)

---

## Български

Учебни бележки и начални примери за програмиране на [Clojure](https://clojure.org/).

### Структура на хранилището

```text
Clojure/
├── .gitignore
├── ControlFlow.clj
├── learnclojure.clj
├── LICENSE
├── README.md
└── Types.clj
```

### Съдържание

- **`ControlFlow.clj`** — дефиниране на стойности с `def`, локални обвързвания с `let` и условен оператор `if` с `empty?`.
- **`learnclojure.clj`** — отпечатване на `"Hello World"` и основни аритметични операции (`+`, `-`, `*`, `/`, вложени изрази).
- **`Types.clj`** — проверка на типове с `type` (цели числа, числа с плаваща запетая, булеви стойности, низове, ключови думи, символи, списъци, вектори, речници и множества) и операции `nth`, `first` и достъп по ключ в map.

`Types.clj` и `ControlFlow.clj` съдържат коментари с линкове към използваната YouTube поредица за Clojure.

### Изисквания

- Java (JDK 8 или по-нова версия)
- [Clojure CLI](https://clojure.org/guides/install_clojure) (`clj` / `clojure`) или редактор с Clojure REPL (напр. VS Code с Calva, IntelliJ с Cursive, Emacs с CIDER)

### Употреба

Стартиране на файл през Clojure CLI:

```bash
clj -M learnclojure.clj
clj -M ControlFlow.clj
clj -M Types.clj
```

> Забележка: Повечето изрази в `learnclojure.clj`, `Types.clj` и `ControlFlow.clj` връщат стойности без изрично извеждане с `print`/`println`. За да видите резултата от всеки израз, заредете и изпълнете формите интерактивно в Clojure REPL (`clj`).

### Лиценз

Този проект е лицензиран под [MIT License](LICENSE).

---

## English

Learning notes and beginner practice examples for [Clojure](https://clojure.org/).

### Repository Structure

```text
Clojure/
├── .gitignore
├── ControlFlow.clj
├── learnclojure.clj
├── LICENSE
├── README.md
└── Types.clj
```

### Contents

- **`ControlFlow.clj`** — defining vars with `def`, local bindings with `let`, and conditional `if` expressions using `empty?`.
- **`learnclojure.clj`** — printing `"Hello World"` and basic arithmetic operations (`+`, `-`, `*`, `/`, nested expressions).
- **`Types.clj`** — inspecting data types with `type` (integers, floats, booleans, strings, keywords, symbols, lists, vectors, maps, and sets), plus `nth`, `first`, and map key lookups.

`Types.clj` and `ControlFlow.clj` include comments linking to the Clojure YouTube tutorial playlist they follow.

### Requirements

- Java (JDK 8 or later)
- [Clojure CLI](https://clojure.org/guides/install_clojure) (`clj` / `clojure`) or an editor with a Clojure REPL (e.g. VS Code with Calva, IntelliJ with Cursive, Emacs with CIDER)

### Usage

Run a file with the Clojure CLI:

```bash
clj -M learnclojure.clj
clj -M ControlFlow.clj
clj -M Types.clj
```

> Note: Most expressions in `learnclojure.clj`, `Types.clj`, and `ControlFlow.clj` return values without explicitly calling `print`/`println`. To see the result of every form, evaluate them interactively in a Clojure REPL (`clj`).

### License

This project is licensed under the [MIT License](LICENSE).
