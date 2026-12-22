<p align="center">
  <img src="assets/header.svg" width="100%" alt="Huzaifah Ishfaq, M.Sc. Cyber Security student at BTU Cottbus. I break weak ciphers in Python, write C for microcontrollers and build real-time apps in Flutter." />
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/huzaifah-ishfaq-qa-engineer/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:huzaifahishfaq@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p align="center">
  🔑 The header starts as <code>MVBIRJIM RCMJIQ</code>: my name, encrypted with the substitution key I recovered in <a href="https://github.com/HuzaifahIshfaq/cryptanalysis-suite">cryptanalysis-suite</a>.
</p>

## 💡 About Me

I'm a software engineer by training, now doing my **M.Sc. in Cyber Security** at **BTU Cottbus-Senftenberg**. I work on **cryptography**, **network security** and **embedded systems**.

- 🎓 B.Sc. Software Engineering, **COMSATS University Islamabad**
- 🧪 Worked as a **QA Engineer** for 2 months
- 🔓 Recovered AES, substitution and XOR keys from ciphertext in **Python**
- 📡 Building wireless clock synchronization in **C** on a microcontroller
- 📱 Built a real-time chat client in **Flutter** with voice messages and read receipts

## 🧰 Tech Stack

<p align="center">
  <img src="assets/stack.svg" width="100%" alt="Python, C, Bash, Dart, Flutter, Socket.IO, Linux, Git" />
</p>

| Area | What I've studied and used |
|---|---|
| 🔐 **Cryptography** | AES-CBC, RSA, ElGamal, Diffie-Hellman, one-time pads, finite fields |
| 🌐 **Network security** | Onion routing, mix networks, anonymity metrics, sensor network security |
| 📡 **Embedded** | UART, CC1101 radio, real-time clocks, RTOS-style frameworks |

## 🚀 Featured Projects

> 👇 Click a project to expand it.

<details open>
<summary><b>🔓 Cryptanalysis Suite: three ciphers, three ways to break them</b></summary>
<br>

Python attacks that recover real keys and plaintext, each with a short explanation of why it works.

<img src="assets/demo-cryptanalysis.svg" width="100%" alt="Terminal output showing the recovered AES key, the decrypted text and the recovered XOR key" />

**How the first attack works:**

```mermaid
flowchart LR
    A["🔒 Double-encrypted file"] --> B["Try all 65,536<br/>weak AES keys"]
    B --> C{"Lowest<br/>entropy?"}
    C -- "7.86: noise" --> B
    C -- "4.24: text" --> D["Substitution<br/>ciphertext"]
    D --> E["Hill climbing with<br/>English quadgrams"]
    E --> F["📖 Plaintext"]
```

- 🗝️ **Weak-key AES-128:** tests all 65,536 possible keys and spots the right one by entropy alone (**4.24** against **7.86** for the closest wrong key), with no known plaintext
- 🧗 **Substitution cipher:** searches 26! possible keys by hill climbing with random restarts until readable English appears
- 📦 **Repeating-key XOR:** recovers a 96-bit key from the fixed bytes every ZIP file contains
- ♾️ **One-time pad:** shows one ciphertext decrypting to two different, equally valid messages, which is what perfect secrecy means

`Python` `PyCryptodome`
&nbsp;·&nbsp; [**Repo →**](https://github.com/HuzaifahIshfaq/cryptanalysis-suite)

</details>

<details>
<summary><b>📡 Wireless Time Sync: keeping microcontroller clocks in step</b></summary>
<br>

A university project in C that synchronizes real-time clocks between devices over radio.

- 📻 Sends and receives over a **CC1101** radio
- ⏰ Synchronizes the hardware **real-time clock**, including BCD conversion
- ⌨️ Takes commands from a **UART** terminal
- 🧵 Runs on a custom RTOS-style framework

`C` `CC1101` `UART` `RTC`
&nbsp;·&nbsp; *Code not public yet*

</details>

<details>
<summary><b>💬 Real-Time Chat: a WhatsApp-style Flutter client</b></summary>
<br>

A mobile chat client that talks to a Socket.IO server in real time.

- ✅ Read receipts that turn blue as soon as the other person opens the chat
- 🎙️ Voice messages: record, send, play and seek
- 📎 Images, video, audio and documents, with download to the device
- 🗑️ Delete for me, or delete for everyone

`Dart` `Flutter` `Socket.IO`
&nbsp;·&nbsp; [**Repo →**](https://github.com/HuzaifahIshfaq/websocket-whatsapp)

</details>

## 💼 Experience

| Role | Duration |
|---|---|
| 🧪 **QA Engineer** | 2 months |

## 🎓 Education

| Degree | University |
|---|---|
| 🔐 **M.Sc. Cyber Security** (current) | Brandenburg University of Technology Cottbus-Senftenberg, Germany |
| 💻 **B.Sc. Software Engineering** | COMSATS University Islamabad, Pakistan |

<p align="center">
  <b>💬 Want to talk security or embedded systems? <a href="https://www.linkedin.com/in/huzaifah-ishfaq-qa-engineer/">Message me on LinkedIn.</a></b>
</p>

<p align="center">
  <img src="assets/footer.svg" width="100%" alt="" />
</p>
