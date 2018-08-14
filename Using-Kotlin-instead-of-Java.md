# Location

The Kotlin port of Keti is currently being maintained in a [separate fork](https://github.com/anubhavi25/keti).

# Impetus

The key reasons for choosing Kotlin instead of other languages are detailed [in this comment](https://github.com/eclipse/keti/pull/23#issue-204474505).

# Getting Started

## Cloning Afresh

```bash
$ git clone --recurse-submodules https://github.com/eclipse/keti.git
```

## Fetching Submodule in an Existing Clone

```bash
$ cd keti
$ git submodule update --init --recursive --remote kotlin
```