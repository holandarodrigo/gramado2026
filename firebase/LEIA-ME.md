# Firebase: ativar o Storage e publicar as regras

Projeto: **gramado-2026** (plano Blaze). Leva uns 5 minutos, pelo computador ou pelo celular.

## 1. Ativar o Storage
1. Abra https://console.firebase.google.com/project/gramado-2026/storage
2. Toque em **Começar** (Get started).
3. Escolha **modo de produção** e a localização sugerida (de preferência `southamerica-east1`, São Paulo).
4. Confirme que o bucket se chama `gramado-2026.firebasestorage.app` (é o que está no app).

## 2. Regras do Storage
Na aba **Regras** do Storage, apague tudo, cole o conteúdo de `storage.rules` e toque em **Publicar**.

## 3. Regras do Firestore
Em **Firestore Database → Regras**, compare com `firestore.rules`.
Se as regras atuais já liberam só os dois e-mails, não precisa mexer.
Se estiverem abertas (`allow read, write: if true` ou com data de expiração), cole `firestore.rules` e publique.

## Como saber se deu certo
No app, abra um card → **📎 Arquivos → Enviar arquivo** e mande um PDF. Se aparecer "Arquivo enviado", está pronto.
- "Storage não ativado no Firebase" → falta o passo 1.
- "Sem permissão no Storage" → falta o passo 2.

## Sobre o link dos arquivos
Cada arquivo abre por um link com chave secreta, guardado no documento da viagem, que só os participantes leem.
Quem tiver esse link consegue abrir o arquivo, então não encaminhe o link para fora da família.
