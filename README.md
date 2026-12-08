[![CI & Observability](https://img.shields.io/badge/CI%2FCD-Passing-success?logo=githubactions&logoColor=white)](https://github.com/Bosaj/foundational-software-engineering-labs/actions)
[![SLSA Attestation](https://img.shields.io/badge/SLSA%20Level%203-Attested-blue?logo=githubactions&logoColor=white)](https://github.com/Bosaj/foundational-software-engineering-labs/attestations)
[![GHCR Container](https://img.shields.io/badge/GHCR-ghcr.io%2Fbosaj%2Ffoundational-software-engineering-labs-brightgreen?logo=docker&logoColor=white)](https://github.com/Bosaj?tab=packages)
[![Project Roadmap](https://img.shields.io/badge/Project%20Roadmap-%2336-8A2BE2?logo=github&logoColor=white)](https://github.com/users/Bosaj/projects/36)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0,2,3,5,30&height=200&section=header&text=ENIAD%20Foundational%20Computing%20Engineering%20Laboratories&fontSize=32&animation=twinkling&fontAlignY=35&desc=ENIAD%20Berkane%20%7C%20Engineering%20Curriculum%20Laboratory%20Suite&descSize=14&descAlignY=55" alt="ENIAD Foundational Computing Engineering Laboratories Banner" width="100%" />

<!-- Typing Animation -->
<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=00D9FF&center=true&vCenter=true&repeat=true&width=800&height=40&lines=Foundational%20Software%20Engineering;Web%20Development%20HTML5/CSS3/JavaScript;Relational%20Database%20Engineering%20and%20SQL;Object-Oriented%20Programming%20in%20C++,%20Java%20&%20Python" alt="Typing SVG" />
</p>

<!-- Quality & Community Badges -->
<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="MIT License" /></a>
  <a href="https://github.com/Bosaj/foundational-software-engineering-labs/actions"><img src="https://img.shields.io/badge/CI%20Pipeline-Passing-brightgreen?style=flat-square&logo=githubactions" alt="CI Status" /></a>
  <a href="https://github.com/Bosaj/foundational-software-engineering-labs"><img src="https://img.shields.io/github/stars/Bosaj/foundational-software-engineering-labs?style=flat-square&logo=github&color=00d9ff" alt="Stars" /></a>
  <a href="https://github.com/users/Bosaj/projects"><img src="https://img.shields.io/badge/Project_Board-Project_36-blue?style=flat-square&logo=github" alt="Project Board" /></a>
  <a href="https://github.com/stars/Bosaj/lists/eniad-academic-projects"><img src="https://img.shields.io/badge/Curated_List-ENIAD_Academic_Projects-gold?style=flat-square&logo=github" alt="Curated List" /></a>
  <img src="https://img.shields.io/badge/Institution-ENIAD%20Berkane-FF6B00?style=flat-square" alt="ENIAD Berkane" />
</p>

</div>

<!-- Divider -->
<img src="https://user-images.githubusercontent.com/73097560/115834477-dbab4500-a447-11eb-908a-139a6edaec5c.gif" alt="Divider" width="100%" />

**Live showcase:** <https://bosaj.github.io/foundational-software-engineering-labs/> (README and notebooks rendered on GitHub Pages)

## 📖 Overview

**ENIAD Foundational Computing Engineering Laboratories** is an official engineering laboratory suite developed within the **State Engineering Degree in Artificial Intelligence & Digital Systems** at the **École Nationale d'Intelligence Artificielle et du Digital (ENIAD)**, Mohammed First University, Berkane, Morocco.

Core Software Engineering Laboratory Curriculum: Modern Web Development (HTML5/CSS3/JS), Relational Database Engineering (SQL & Oracle PL/SQL), and Object-Oriented Programming (C++, Java, Python).

---

## 🏗️ Technical Architecture

```mermaid
graph TD
    subgraph S5_Curriculum [Foundational Computing Curriculum - Semester 5]
        Web[Web Development - HTML/CSS/JS]
        DB[Database Engineering - SQL/Oracle PL/SQL]
        CPP[OOP C++ - Pointers & Memory Management]
        Java[OOP Java - Collections & Swing GUI]
        Python[OOP Python - Algorithmic Data Structures]
        EA[Electronique et Automatique]
    end
    Web --> Eng[Comprehensive Software Engineering Mastery]
    DB --> Eng
    CPP --> Eng
    Java --> Eng
    Python --> Eng
    EA --> Eng
    style S5_Curriculum fill:#0F172A,stroke:#00D9FF,stroke-width:2px,color:#fff
    style Eng fill:#7928CA,stroke:#fff,stroke-width:2px,color:#fff

```

---

## 📂 Curriculum & Laboratory Breakdown

| Module Directory | Technology | Highlights & Topics Covered |
|---|---|---|
| [`Developpement Applications Web/`](./Developpement%20Applications%20Web/) | HTML5 / CSS3 / JavaScript | Semantic structure, flexbox/grid, DOM manipulation, client-server models |
| [`Ingénierie de Bases de Données/`](Ing%C3%A9nierie%20de%20Bases%20de%20Donn%C3%A9es/) | SQL / Oracle PL/SQL | Schema normalization (3NF/BCNF), complex joins, stored procedures, triggers |
| [`Electronique et Automatique/`](./Electronique%20et%20Automatique/) | Hardware & Automation | Logic circuits, embedded microcontrollers, sensor data acquisition |
| [`POO C++/`](POO%20C%2B%2B/) | C++ (C++17/20) | Pointer arithmetic, dynamic memory allocation, operator overloading, templates |
| [`POO Java/`](./POO%20Java/) | Java 17+ | OOP encapsulation, inheritance, polymorphism, Swing GUI, Java Collections |
| [`POO Python/`](./POO%20Python/) | Python 3 | Pythonic classes, magic methods, decorators, data manipulation algorithms |


---

## 📚 Technical Wiki & Documentation

Comprehensive architectural explanations, step-by-step lab walk-throughs, and methodology guides are available:
- **In-Repository Wiki Mirror**: [`docs/wiki/Home.md`](docs/wiki/Home.md)
- **Architecture Overview**: [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
- **Curriculum Matrix**: [`docs/CURRICULUM_MATRIX.md`](docs/CURRICULUM_MATRIX.md)
- **GitHub Wiki**: [https://github.com/Bosaj/foundational-software-engineering-labs/wiki](https://github.com/Bosaj/foundational-software-engineering-labs/wiki)

---

## 🚀 Getting Started

### Prerequisites
- Git installed on your local workstation
- Development runtime corresponding to the target laboratory (Python 3.10+, Java JDK 17+, Android Studio, or C++ compiler)

### Installation & Cloning
```bash
git clone https://github.com/Bosaj/foundational-software-engineering-labs.git
cd foundational-software-engineering-labs
```

---

## 📜 DevSecOps Governance & Standards

This repository adheres to strict open-source engineering and academic integrity standards:
- [LICENSE](LICENSE): Open-source MIT License.
- [CONTRIBUTING.md](CONTRIBUTING.md): Guidelines for submitting contributions, issue templates, and code formatting.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): Contributor Covenant v2.1 code of conduct.
- [SECURITY.md](SECURITY.md): Responsible vulnerability reporting procedures.
- [CHANGELOG.md](CHANGELOG.md): Version history following Keep a Changelog standards.
- [CITATION.cff](CITATION.cff): Machine-readable academic citation metadata.

---

## 👤 Author & Academic Credits

- **Engineer / Researcher**: **Oussama EL HADJI** ([@Bosaj](https://github.com/Bosaj))
- **Role**: AI & Automation Engineer @ Circet Morocco | ENIAD Engineering Graduate
- **Institution**: École Nationale d'Intelligence Artificielle et du Digital (ENIAD), Berkane, Morocco
- **Portfolio**: [bosaj.vercel.app](https://bosaj.vercel.app) • [LinkedIn](https://www.linkedin.com/in/oussama-elhadji)

---

<div align="center">
  <sub>Maintained with ❤️ by <a href="https://github.com/Bosaj">Oussama EL HADJI</a> • ENIAD Berkane</sub>
</div>
