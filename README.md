# Daniel Jaouen

Software developer with a background in operations research. I like
functional languages, the BEAM, Lisps, and tools that are configured the way
I already work.

More about me and my work: **[danieljaouen.com](https://danieljaouen.com/)**.

## Education

**Cornell University**, B.S. in Operations Research, 2010

Operations research is the mathematics of making decisions: optimization
(linear, integer and dynamic programming), probability, statistics,
stochastic processes and simulation. It still shapes how I write software:
model the problem first, then let the structure of the model guide the code.

## Lepton OS

**[Lepton](https://github.com/danieljaouen/lepton)** is a Unix-like
operating system for aarch64 whose entire userland is written in Elixir and
runs on the BEAM as PID 1. It boots from a UEFI ISO in UTM or QEMU.
Site and docs: **[trylepton.app](https://trylepton.app/)**.

I've built it in collaboration with Claude (Anthropic's AI model, through
Claude Code). I set the direction, designed the features, tried them out in
Lepton and decided what shipped. Claude wrote much of the code with me,
under the project's rules: every change comes with tests and documentation,
and every release gets a version bump. By now Lepton is developed and
released from *inside Lepton itself*: Claude Code runs in a Lepton terminal,
and the ISO is built and published from there.

What's in it, all in Elixir (about 74,000 lines):

- **The system**: init as PID 1, module loading, netlink networking with
  DHCP, Wi-Fi (via wpa_supplicant), Bluetooth, sound, USB storage and
  displays, users and permissions, services, cron, NTP and printing
- **A terminal stack**: a TTY line discipline, a VT100/xterm emulator, a
  shell (`lsh`), coreutils and a tmux-compatible multiplexer
- **Developer tools**: a Spacemacs-style editor (`le`, with Org mode and a
  magit-style git interface), a git implementation that talks to GitHub,
  `gh`, SSH and sshd, PostgreSQL setup and Phoenix support
- **Photon**, a Wayland compositor with two window managers, including a
  Windows 95-style "classic" desktop with a taskbar, Start menu, Wi-Fi,
  Bluetooth and volume applets, and an emoji picker. It runs Firefox
  natively, with Korean input (Hangul composition) and other input sources.
- **Your dotfiles as configuration**: Spacemacs key bindings, tmux key
  tables, git and zsh aliases and the starship prompt are read from the
  files themselves
- **The build tooling, also Elixir**: cpio, FAT12 and ISO 9660/El Torito
  writers, an ELF dependency resolver and a package fetcher, producing a
  bootable ISO released on
  [GitHub](https://github.com/danieljaouen/lepton.iso/releases)
- **Testing**: an ExUnit suite of over 900 tests that runs on the host and
  inside a booted Lepton VM

## Skills

- **Languages**: Elixir and Erlang/OTP; Python; Swift; Lisps (LFE, Hy,
  Emacs Lisp); shell
- **Web**: Phoenix and LiveView, Svelte
- **Systems**: Linux internals, boot and init, terminals and escape
  sequences, the Wayland protocol, aarch64 virtualization (UTM, QEMU)
- **Data and math**: optimization and dynamic programming, statistics, and
  machine learning in Elixir (Livebook, Axon) and Python
- **Tools**: git and GitHub, Emacs/Spacemacs, tmux, zsh and fish, and
  working effectively with AI coding assistants

## Other projects

- [dotfiles](https://github.com/danieljaouen/dotfiles): my environment, which
  Lepton reads as its configuration
- [2Password](https://github.com/danieljaouen/2Password): a password manager
  for macOS with a local vault file (Swift)
- [yvvid](https://github.com/danieljaouen/yvvid): a window-layout tool for
  ARM64 Macs (Swift)
- [dynamic-programming-in-elixir](https://github.com/danieljaouen/dynamic-programming-in-elixir)
  and [in LFE](https://github.com/danieljaouen/dynamic-programming-in-lfe):
  classic DP problems in functional languages
- [pi-radio-hylang](https://github.com/danieljaouen/pi-radio-hylang): an
  internet radio for the Raspberry Pi in Hy and Flask
