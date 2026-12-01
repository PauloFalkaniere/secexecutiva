# Secretaria Executiva

Sistema da secretaria executiva do presbitério: protocolo de documentos, reuniões (com chamada por dia e etiquetas de presença), comissões, cadastros e decisões.

É um site estático (hospedado no GitHub Pages). Os dados ficam no **Firebase** (Google), com login por e-mail e senha: cada conta só enxerga os próprios dados.

Sem o Firebase configurado, o sistema funciona em **modo local**: sem login e com os dados guardados só no navegador.

## Arquivos

- `index.html`: a página do sistema (só a estrutura).
- `app.js`: todo o funcionamento do sistema.
- `styles.css`: cores, tamanhos e layout.
- `config.js`: a configuração do seu projeto Firebase.
- `firestore.rules`: as regras de segurança do banco (quem pode ler e gravar o quê).
- `vendor/`: bibliotecas usadas pelo sistema (Firebase 13.4.0, jsPDF, pdf-lib), guardadas aqui para o site não depender de sites externos.

**Para publicar uma atualização**, envie todos esses arquivos, não só o `index.html`.

## Por que Firebase

O plano gratuito do Firebase (Spark) **não pausa o projeto por falta de uso**, ao contrário do Supabase gratuito, que pausava o projeto depois de alguns dias com pouco movimento.

O plano gratuito inclui:
- 1 GiB de banco de dados;
- 50 mil leituras e 20 mil gravações por dia;
- login ilimitado por e-mail e senha.

Para uma secretaria, isso sobra.

Os anexos (PDFs) e a fonte das etiquetas ficam guardados dentro do próprio banco (Firestore), divididos em partes. Assim não é preciso o Cloud Storage, que no Firebase exige cadastrar um cartão (plano Blaze).

## Configurar o Firebase (uma vez só)

1. Acesse [console.firebase.google.com](https://console.firebase.google.com) com sua conta Google e clique em **Criar um projeto** (ex.: `secretaria-executiva`). O Google Analytics pode ficar desativado.
2. **Login:** no menu, **Criação → Authentication → Vamos começar → E-mail/senha** → ative a primeira opção (E-mail/senha) → **Salvar**.
3. **Domínio do site:** ainda em Authentication, abra **Configurações → Domínios autorizados → Adicionar domínio** e informe `SEU-USUARIO.github.io` (o domínio do GitHub Pages, sem `https://` e sem a pasta).
4. **Banco de dados:** **Criação → Firestore Database → Criar banco de dados**.
   - Escolha a região **southamerica-east1 (São Paulo)**.
   - Comece no **modo de produção**.
5. **Regras de segurança:** na aba **Regras** do Firestore, apague o que houver, cole todo o conteúdo do arquivo `firestore.rules` e clique em **Publicar**.
6. **Chaves do site:** em **Configurações do projeto** (engrenagem) → **Seus apps** → ícone **`</>`** (Web).
   - Dê um nome (ex.: `site`) e registre. Não é preciso marcar o Firebase Hosting.
   - Copie o objeto `firebaseConfig` que aparece.
7. Abra o `config.js` e troque `window.SECEX_FIREBASE_CONFIG = null;` pelo objeto copiado, por exemplo:

   ```js
   window.SECEX_FIREBASE_CONFIG = {
     apiKey: "AIza...",
     authDomain: "secretaria-executiva.firebaseapp.com",
     projectId: "secretaria-executiva",
     appId: "1:000000000000:web:abc123",
   };
   ```

   Esses valores são públicos por natureza: quem protege os dados são as regras do passo 5.

## Senha e e-mails

- Crie sua conta pelo próprio site, em "Criar uma conta", com pelo menos 8 caracteres de senha. O Firebase manda um e-mail de confirmação.
- "Esqueci a senha" manda um link de redefinição para o e-mail cadastrado.

## Backup

Em **Meu presbitério → Configurações gerais → Backup dos dados**:

- **Exportar backup** baixa um arquivo `.json` com tudo: cadastros, documentos, reuniões e anexos. Guarde-o em lugar seguro de tempos em tempos.
- **Importar backup** restaura um arquivo desses. **Atenção:** a importação substitui todos os dados atuais da conta.

## Publicar no GitHub Pages

No repositório: **Settings → Pages → Source: Deploy from a branch → Branch: `main` / `(root)` → Save**. Em um ou dois minutos o GitHub mostra o endereço público.
