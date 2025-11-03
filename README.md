# FitLife - SPA Interativo
[Link do projeto no GitHub Pages](https://m-pires11.github.io/fitlife-Atividade3/)

## Descrição
O **FitLife** é um site de treinos que funciona como **SPA (Single Page Application)**, permitindo navegar entre Início, Treinos e Cadastro **sem recarregar a página**.  

O formulário de cadastro possui **validação de campos** e salva os dados no **LocalStorage** do navegador.

---

## Funcionalidades
- Navegação dinâmica entre páginas (SPA)  
- Menu hambúrguer responsivo em telas pequenas  
- Validação de formulário com mensagem de sucesso/erro  
- Armazenamento local dos dados do usuário (LocalStorage)  
- Layout responsivo e moderno

---

## Estrutura do Projeto
```
fitlife/
├── index.html           # Página inicial
├── cadastro.html        # Página de cadastro
├── projetos.html        # Página de treinos/projetos
├── README.md            # Arquivo de descrição do projeto
└── assets/
    ├── css/
    │   └── style.css   # Arquivo de estilos CSS
    ├── js/
    │   ├── script.js       # JavaScript principal (menu, SPA, formulário)
    │   ├── templates.js    # JavaScript de templates (SPA)
    │   └── validacao.js    # JavaScript de validação de formulário
    └── img/
        ├── forca.jpg
        ├── flexibilidade.jpg
        ├── yoga.jpg
        ├── pilates.jpg
        ├── cardio.jpg
        └── circuito.jpg
```

