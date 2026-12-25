<div align="center">

<img src="docs/marca/logo.svg" alt="Logo: Bio" width="120" />

# Bio: todos os links de Estevam Souza

**Uma página só com redes, contatos e destaques, montada a partir de um arquivo JSON.**

Página de links em Astro 4, baseada no tema de código aberto [AstroLinkHub](https://github.com/MarcosKlender/AstroLinkHub), de Marcos Klender. Cores, foto, redes e botões mudam no `index.json`, sem tocar em código.

🔗 **Produção:** [bio-estevam.vercel.app](https://bio-estevam.vercel.app) · **Tema original:** [astro.build/themes/details/astrolinkhub/](https://astro.build/themes/details/astrolinkhub/)

> 🤝 **Vai continuar o projeto (você ou outro agente/dev)?** Quase toda mudança é no [`index.json`](index.json). Os nomes de rede (`network`) diferenciam maiúsculas de minúsculas e precisam existir em `src/icons/`.

<br/>

![Astro 4](https://img.shields.io/badge/Astro_4-BC52EE?style=for-the-badge&logo=astro&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## 📑 Sumário

1. [O que é](#-o-que-é)
2. [É um SaaS ou Micro-SaaS?](#-é-um-saas-ou-micro-saas)
3. [Visão geral em números](#-visão-geral-em-números)
4. [O que dá para mudar no index.json](#-o-que-dá-para-mudar-no-indexjson)
5. [Redes disponíveis](#-redes-disponíveis)
6. [Arquitetura](#-arquitetura)
7. [Como rodar localmente](#-como-rodar-localmente)
8. [Estrutura de pastas](#-estrutura-de-pastas)
9. [Perguntas frequentes](#-perguntas-frequentes)
10. [Licença](#-licença)

---

## 🎯 O que é

Página de links (link in bio) de Estevam Souza, feita em Astro 4 sobre o tema AstroLinkHub: redes, contatos e destaques editados num arquivo JSON, sem tocar em código. Código aberto, licença MIT.

---

## 🏷 É um SaaS ou Micro-SaaS?

Página pessoal sobre um tema de código aberto. Não tem planos nem cobrança.

---

## 📊 Visão geral em números

| Item | Quantidade |
|---|---|
| Arquivos no repositório | 40 |
| Linhas de código | 771 |
| Linguagens principais | Astro, JavaScript (módulos), TypeScript |

Contagem de 25/12/2026, sem dependências nem arquivos gerados pela instalação.

---

## 🧩 O que dá para mudar no index.json

| Bloco | O que controla |
|---|---|
| `html` | idioma, título, descrição e favicon |
| `background` | duas cores do fundo (iguais para cor lisa) |
| `header` | foto, nome e apresentação |
| `socials` | ícones das redes |
| `featured` | destaques com imagem ou cor |
| `buttons` | botões de link |
| `footer` | rodapé |

---

## 🔗 Redes disponíveis

`Discord`, `Facebook`, `GitHub`, `Instagram`, `Link`, `LinkedIn`, `Mail`, `Map`, `Medium`, `Spotify`, `TikTok`, `Twitch`, `WhatsApp`, `X` e `YouTube`.

Para uma rede nova, crie `src/icons/Nome.astro` com um ícone do [Tabler Icons](https://tabler.io/icons).

---

## 🧠 Arquitetura

```text
index.json ──► src/pages/index.astro ──► seções ──► HTML estático ──► Vercel
```

Não há servidor, banco nem variável de ambiente.

---

## 💻 Como rodar localmente

Requer Node.js 18.17.1 ou mais novo.

```bash
pnpm install
pnpm dev        # http://localhost:4321
pnpm build && pnpm preview
```

---

## 📁 Estrutura de pastas

```text
index.json                todo o conteúdo da página
src/pages/                a página
src/components/sections/  cada bloco
src/icons/                ícones das redes
public/                   foto e favicon
```

---

## ❓ Perguntas frequentes

**Posso usar para a minha página?**
Sim, pela licença MIT. Mantenha o crédito ao autor do tema.

**Troquei a foto e nada mudou. Por quê?**
Confira se o arquivo está em `public/` e se o caminho em `header.image` começa com `/`.

---

## 📄 Licença

MIT, com os créditos do tema original. Veja [LICENSE](LICENSE).

---

<div align="center">

Feito por [Estevam Souza](https://www.estevamsouza.com.br)

</div>
