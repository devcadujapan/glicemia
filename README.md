# 💧 Minha Glicemia

Aplicativo web simples para **registrar e acompanhar a glicemia** direto no celular. Feito em HTML, CSS e JavaScript puro, sem dependências, sem servidor e sem cadastro. Funciona como PWA: pode ser instalado na tela inicial e usado offline.

## Funcionalidades

- Registro da glicemia em **mg/dL**, com o **momento da medição** (Jejum, Pós-refeição ou Outro)
- Data e hora preenchidas automaticamente (editáveis) e campo de observações
- Classificação automática de cada medição, com cores
- Histórico com a última medição, média das últimas 7 e total de registros
- Exclusão de registros
- Exportação para **Excel (CSV)**
- Design colorido e moderno, pensado para a tela do smartphone
- Instalável e funcional offline (PWA)

## Classificação (mg/dL)

| Classificação          | Critério                                         |
|------------------------|--------------------------------------------------|
| Glicemia baixa         | abaixo de 70 (em qualquer momento)               |
| Normal                 | Jejum: 70 a 99 · Pós-refeição/Outro: 70 a 139    |
| Faixa de pré-diabetes  | Jejum: 100 a 125 · Pós-refeição/Outro: 140 a 199 |
| Faixa de diabetes      | Jejum: 126 ou mais · Pós-refeição/Outro: 200 ou mais |
| Muito alta             | 300 ou mais (em qualquer momento)                |

> ⚠️ **Aviso:** este app é apenas um registro pessoal. A classificação é informativa, baseada em valores de referência, e **não é diagnóstico nem substitui a avaliação de um médico**. Em caso de valores muito baixos ou muito altos, ou de sintomas, procure atendimento médico.

## Estrutura do projeto

```
/
├── index.html      # App completo (interface, estilos e lógica)
├── manifest.json   # Configuração para instalar como app (PWA)
├── sw.js           # Service worker (cache para uso offline)
├── icon.svg        # Ícone do app
└── README.md       # Este arquivo
```

## Como hospedar no GitHub Pages

1. Crie um repositório no GitHub (por exemplo, `glicemia`).
2. Envie `index.html`, `manifest.json`, `sw.js` e `icon.svg` para a **raiz** do repositório.
3. Vá em **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**, selecione a branch `main` e a pasta `/ (root)`, e salve.
5. Aguarde alguns minutos. O app ficará em:

```
https://SEU-USUARIO.github.io/glicemia/
```

## Como instalar no celular

- **Android (Chrome):** abra o endereço, toque no menu ⋮ e escolha **Adicionar à tela inicial** (ou **Instalar app**).
- **iPhone (Safari):** abra o endereço, toque em **Compartilhar** e escolha **Adicionar à Tela de Início**.

## Onde ficam os dados

Os registros são salvos **apenas no navegador do seu aparelho** (`localStorage`, chave `glicemia_registros`). Nada é enviado para a internet.

- os dados **não são sincronizados** entre aparelhos;
- limpar os dados do navegador **apaga o histórico**;
- vale **exportar o CSV** de vez em quando como backup.

## Exportação para Excel

Na aba **Histórico**, toque em **Exportar para Excel (CSV)**. O arquivo usa `;` como separador e UTF-8, e abre normalmente no Excel e no Google Planilhas. Colunas: Data, Hora, Glicemia (mg/dL), Momento, Classificação e Observações.

## Atualizando o app

Depois de substituir os arquivos no GitHub, o celular pode continuar mostrando a versão antiga por causa do cache offline. Feche o app e abra de novo (às vezes duas vezes). Em mudanças grandes, altere o nome do cache em `sw.js` (por exemplo, de `glicemia-v1` para `glicemia-v2`).

## Tecnologias

- HTML5, CSS3 e JavaScript (sem frameworks)
- localStorage para armazenamento
- Service Worker e Web App Manifest (PWA)

---

Desenvolvido por [Carlos Hisaba](https://hisaba-dev.com/).  
© 2026 Todos os direitos reservados.
