<a href="https://iagodevtech.github.io/Tareffy/"><img src="https://raw.githubusercontent.com/iagodevtech/Iagodevtech/readme/assets/projetos/tareffy.svg" width="100%" alt="Tareffy: gerenciador de tarefas e projetos com Kanban, equipes e relatórios" /></a>

<p align="center">
  <a href="https://iagodevtech.github.io/Tareffy/"><img src="https://img.shields.io/badge/ver%20online-2dd4bf?style=for-the-badge&logo=githubpages&logoColor=0d1117" alt="Ver online" /></a>
  <img src="https://img.shields.io/badge/vers%C3%A3o-1.0.0-818cf8?style=for-the-badge" alt="Versão 1.0.0" />
  <img src="https://img.shields.io/github/last-commit/iagodevtech/Tareffy/master?style=for-the-badge&color=30363d&label=%C3%BAltima%20altera%C3%A7%C3%A3o" alt="Última alteração" />
</p>

Gerenciador de tarefas e projetos para equipes: quadro Kanban com arrastar e soltar, equipes com convite por e-mail, projetos com prazo e progresso, e relatórios. Está no ar em [iagodevtech.github.io/Tareffy](https://iagodevtech.github.io/Tareffy/).

## ✨ O que tem

- **Kanban** com arrastar e soltar, inclusive no celular, com comentários e issues nos cartões.
- **Equipes** com convite por e-mail e papéis de admin, membro e dev.
- **Projetos** ligados à equipe, com status, progresso e prazo. O acesso é controlado por políticas RLS no Supabase.
- **Dashboard** com estatísticas, relatórios em PDF e log de atividades.
- Tema claro e escuro, menu lateral recolhível e layout responsivo.

O histórico da versão está em [RELEASE_NOTES_v1.0.0.md](RELEASE_NOTES_v1.0.0.md) e [CHANGELOG.md](CHANGELOG.md).

## 🧰 Stack

| Camada | Tecnologias |
|---|---|
| Interface (`frontend/`) | React 18, TypeScript, Tailwind CSS, Framer Motion, react-beautiful-dnd, Recharts |
| Dados e login | Supabase: PostgreSQL, Auth, Storage e RLS |
| E-mail | EmailJS para os convites |
| API opcional (`backend/`) | Node.js, Express, Prisma e Socket.io |
| Publicação | GitHub Pages, com build pelo GitHub Actions a cada push na `master` |

## 🚀 Como rodar

```bash
git clone https://github.com/iagodevtech/Tareffy.git
cd Tareffy/frontend
npm install --legacy-peer-deps
```

Crie `frontend/.env.local` com os dados do seu projeto no Supabase:

```env
REACT_APP_SUPABASE_URL=https://SEU-PROJETO.supabase.co
REACT_APP_SUPABASE_ANON_KEY=sua-chave-anon
```

Os esquemas do banco estão nos arquivos `supabase-*.sql` da raiz. Depois, `npm start` abre o app em http://localhost:3000.

---

Feito por [Iago Alves Medeiros](https://github.com/iagodevtech) · [Cerne Labs](https://cernelabs.com.br)
