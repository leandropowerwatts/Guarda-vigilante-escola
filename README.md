# Guarda Escolar - Controle de Escalas e Presença

Este é um sistema de controle de escalas e presença para a Guarda Escolar, desenvolvido em HTML, CSS (Bootstrap) e JavaScript, utilizando o **Firebase** (Authentication e Firestore) como backend.

## Estrutura do Projeto

O projeto consiste em um único arquivo:

- `index.html`: Contém toda a estrutura HTML, estilos CSS e o código JavaScript para a lógica do aplicativo e integração com o Firebase.

## Configuração do Firebase

**IMPORTANTE:** Para que o sistema funcione corretamente, você deve substituir as credenciais de configuração do Firebase no arquivo `index.html`.

1.  **Crie um projeto no Firebase** (se ainda não o fez).
2.  **Habilite o Firebase Authentication** (método de login por Email/Senha).
3.  **Habilite o Firestore Database**.
4.  **Obtenha as configurações do seu aplicativo web** no console do Firebase.

No arquivo `index.html`, localize a seção `// CONFIGURAÇÃO DO FIREBASE` (aproximadamente na linha 880) e substitua os valores:

```javascript
        // --------------------------------------------------------------------------------
        // CONFIGURAÇÃO DO FIREBASE
        // --------------------------------------------------------------------------------
        // **IMPORTANTE**: Substitua as chaves abaixo pelas suas credenciais do Firebase.
        const firebaseConfig = {
            apiKey: "SUA_API_KEY",
            authDomain: "SEU_AUTH_DOMAIN",
            projectId: "SEU_PROJECT_ID",
            storageBucket: "SEU_STORAGE_BUCKET",
            messagingSenderId: "SEU_MESSAGING_SENDER_ID",
            appId: "SEU_APP_ID"
        };
```

## Hospedagem no GitHub Pages

Como este é um site estático, você pode hospedá-lo facilmente usando o **GitHub Pages**:

1.  Crie um novo repositório no GitHub.
2.  Faça o upload dos arquivos `index.html` e `README.md`.
3.  Vá para as configurações do seu repositório, encontre a seção **GitHub Pages** e configure-a para servir a partir do branch principal (`main` ou `master`).

## Correção da Escala

O problema de a escala não aparecer foi corrigido. A lógica anterior não estava filtrando as escalas pela **semana** atual. As seguintes linhas foram adicionadas/modificadas no código JavaScript para garantir que apenas as escalas da semana atual sejam carregadas:

-   A função `getWeekNumber(d)` foi adicionada para calcular o número da semana ISO 8601.
-   As funções `loadUserSchedule()` e `loadWeeklySchedule()` agora incluem um filtro `.where('semana', '==', currentWeek)` na consulta ao Firestore.
-   A função `createSchedule()` agora salva o campo `semana` na coleção `escalas`.

Com essas correções, as escalas salvas devem aparecer corretamente no painel do vigilante.

---
*Desenvolvido por Manus para o usuário.*
