<div align="center">
    <a href="#" target="_blank">
      <img src="public/preview.png" alt="Node JS tutorial for begnners">
    </a>
  <h3 align="center">Node JS tutorial for begnners</h3>
</div>

##  <br /> 📋 <a name="table">Table of Contents</a>

- ✨ [What is Node](#What-is-Node)
- ⚙️ [Node Architecture](#Node-Architecture)
- 🔋 [How Node Works](#How-Node-Works)
- 🚀 [Installing Node](#Installing-Node)
- ⚙️ [First Node Program ](#First-Node-Program )
- 🚀 [Node Module System](#Node-Module-System)
- 🔋 [Global Object](#Global-Object)
- ✨ [Modules](#Modules)
- ⚙️ [Creating a Module](#Creating-a-Module)
- 🔋 [Loading a Module](#Loading-a-Module)
- 🚀 [Module Wrapper Function](#Module-Wrapper-Function)
- ⚙️ [Path Module ](#Path-Module)
- 🚀 [OS Module](#OS-Module)
- 🔋 [File System Module](#File-System-Module)
- 🚀 [Events Module](#Events-Module)
- ⚙️ [Event Arguments](#Event-Arguments)
- 🚀 [Extending EventEmitter](#Extending-EventEmitter)
- 🔋 [HTTP Module](#HTTP-Module)

##  <br /> <a name="What-is-Node">✨ What is Node?</a>

- [x] Node js is an opensource cross platform `**runtime environment**` for executing JavaScript code.
- [x] Node js is used to build back-end services aka APIs(Application Programming Interfaces).
  - [x] APIs power client applications like a web app, mobile app.
- [x] Node builds highly scalable, data intensive and real time backend apps or services that power client apps.

### Why Node?

- [x] Great for prototyping and agile development
- [x] For building superfast and highly scalable applications
- [x] JavaScript everywhere.
- [x] Builds cleaner and more consistent codebase.
- [x] Large ecosystem of opensource libraries

##  <br /> <a name="Node-Architecture">⚙️ Node Architecture</a>

- [x] Node is a **runtime environment** for executing JavaScript code.

What does **runtime environment** mean?

- Browsers provide **runtime environment** to run JS code like Google - V8, Edge - Chakra, Mozilla - Spider Monkey.
- Node came from a combination of `Chrome V8` engine + C++ application to make a `Node.exe` 
- **Ryan Dahl** got Google's V8 engine(fastest JS engine) & embedded it insode a `C++` program = `Node.exe`.
- [x] Node is a program that includes a V8 JS engine and some additional modules that give capabilities not vailable inside browsers.
- [ ] **Node is NOT a programming language nor a framework**.


##  <br /> <a name="How-Node-Works">🔋 How Node Works</a>

- [x] Node applications are highly scalable & this is because of the `non-blocking / **ASYNCHRONOUS**` Of Node.
- [ ] Node applications are **`single threaded`** when performing calculations to serve one client; other clients have to **WAIT** & that's why Node shouldn't be used for `**CPU-intensive apps**` & Node should only be used for `data intensive and real time backend apps`.
- [ ] Node applications are **asynchronous** by default.
- [ ] Node is ideal for **I/O-intensive** apps.

> Node should `**NOT**` be used for `**CPU-intensive apps**` like:-
> 
> - Video encoding
> - Image manipulation service

