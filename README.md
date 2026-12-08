<p align="center">
  <img src="./public/readme/animated-hero.svg" alt="Duplicate Remover GUI — Java Swing Integer Array Deduplication Utility." width="100%">
</p>

<p align="center">
  <img alt="Java" src="https://img.shields.io/badge/Java-Swing%20GUI-007BA7?style=flat-square&labelColor=050505&logo=openjdk&logoColor=F8FAFC">
  <img alt="DSA" src="https://img.shields.io/badge/Algorithm-Order-Preserving%20Dedup-00A6D6?style=flat-square&labelColor=050505">
  <img alt="Branch" src="https://img.shields.io/badge/Source-javacode%20branch-8B5CF6?style=flat-square&labelColor=050505">
</p>

<h3 align="center">A Java Swing desktop utility that removes duplicate integers from space-separated input arrays while preserving first-seen element order.</h3>

<p align="center">
  <a href="#-the-problem">The problem</a> ·
  <a href="#-the-solution">The solution</a> ·
  <a href="#-how-it-works">How it works</a> ·
  <a href="#-order-preserving-deduplication">Order-Preserving Deduplication</a> ·
  <a href="#-workflow">Workflow</a> ·
  <a href="#-architecture">Architecture</a> ·
  <a href="#-local-setup--usage">Setup</a>
</p>

---

## ◆ The problem

Array deduplication is a foundational data-processing step, yet learners often struggle to trace how nested checks preserve original insertion order.

A focused GUI tool makes array filtering interactive and immediately verifiable:

**How does an order-preserving pass isolate unique integers cleanly with input validation?**

---

## ◆ The solution

Duplicate Remover GUI (`removeduplicatesofdata.java`) wraps deterministic array deduplication inside a clean Swing window:

- Space-separated integer input via `JTextField`
- Order-preserving deduplication checking each element against already accepted entries in `res`
- Exact output trimming via `Arrays.copyOfRange(res, 0, k)`
- Scrollable `JTextArea` output with `Invalid Input! Enter only integers.` error guard

```text
Read Space-Separated Input
       ↓
Parse Integer Array
       ↓
Scan Against Unique Buffer (res[0..k])
       ↓
Trim With Arrays.copyOfRange
       ↓
Display Unique Array
       ↺
```

Implemented in `removeduplicatesofdata.java` on the `javacode` branch.

---

## ◆ How it works

<p align="center">
  <b>Enter Numbers → Parse Tokens → Filter Repeats → Slice Buffer → Display</b>
</p>

<table>
<tr>
<td width="33%" valign="top">

**Whitespace Parsing**

Splits input cleanly on `\\s+` and validates each integer before processing.

</td>
<td width="33%" valign="top">

**Order Preservation**

Maintains the exact order in which each unique integer first appears.

</td>
<td width="33%" valign="top">

**Trimmed Output**

Uses `Arrays.copyOfRange(res, 0, k)` and `Arrays.toString(...)` for crisp formatting.

</td>
</tr>
<tr>
<td valign="top">

**Safe Error Guard**

Catches non-integer tokens cleanly and prints a helpful guidance message.

</td>
</tr>
</table>

---

## ◆ Order-Preserving Deduplication

`removeduplicatesofdata` connects Swing input handling directly to explicit array manipulation:

- Compact `400x300` `JFrame` with scrollable output pane.
- Zero external dependencies beyond JDK `javax.swing` and `java.util.Arrays`.

<table>
<tr>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/dedup-algorithm.svg" alt="Unique Buffer Filtering" width="100%"></td>
<td width="50%" valign="top"><img src="./public/readme/feature-illustrations/swing-output.svg" alt="Validated Input & Output" width="100%"></td>
</tr>
</table>

---

## ◆ Workflow

<p align="center">
  <img src="./public/readme/workflow.svg" alt="Duplicate Remover GUI Workflow" width="100%">
</p>

A clean linear pass filters duplicates while leaving the order of first occurrences intact.

---

## ◆ Why Duplicate Remover GUI

Bridging textbook array loops with an interactive Swing window makes verifying edge cases fast and intuitive.

**One input box. Order preserved. Instant unique array.**

---

## ◆ Product

### GUI Window (`removeduplicatesofdata`)

Configures input field, `Remove Duplicates` button, and scrollable result area.

### Deduplication Handler (`actionPerformed`)

Parses integer tokens, filters duplicates, and formats output.

---

## ◆ Technology

| Layer | Technology |
| --- | --- |
| Language | Java (JDK) |
| UI Toolkit | Java Swing (`JFrame`, `JTextField`, `JTextArea`, `JScrollPane`) |
| Utilities | `java.util.Arrays` (`copyOfRange`, `toString`) |
| Source Branch | `javacode` (`removeduplicatesofdata.java`) |

---

## ◆ Architecture

<p align="center">
  <img src="./public/readme/architecture.svg" alt="Duplicate Remover GUI System Architecture" width="100%">
</p>

- Source code (`removeduplicatesofdata.java`) resides on the `javacode` branch.

---

## ◆ Local Setup & Usage

Checkout the `javacode` branch where `removeduplicatesofdata.java` resides:

```bash
git clone https://github.com/pothireddybhavyasri/remove_duplicates.git
cd remove_duplicates
git checkout javacode
javac removeduplicatesofdata.java
java removeduplicatesofdata
```

---

## ◆ Source

[**https://github.com/pothireddybhavyasri/remove_duplicates**](https://github.com/pothireddybhavyasri/remove_duplicates)

---

## ◆ Built with purpose

> **Connecting core array algorithms to a clean desktop window turns abstract loops into tangible utilities.**

**Enter integers. Remove duplicates. Preserve order.**
