# Selvaggem System V5.0

Projeto Android (WebView + Kotlin) baseado na versão V4.1.

## Build no GitHub Actions
1. Envie o conteúdo deste ZIP para um repositório GitHub.
2. Abra **Actions** e execute **Build Selvaggem V5 APK** (ou faça push na branch `main`).
3. Baixe o artefato `selvaggem-v5-debug-apk` da execução concluída.

## Alterações V5 incluídas neste pacote
- Onboarding inicial com escolha SIM/NÃO e criação de perfil (nome, apelido, idade, sexo e avatar simbólico).
- Confirmação manual de dificuldade de 1 a 10 antes de conceder XP; multiplicador de 0,75x a 1,40x e registro da dificuldade no histórico.
- Sessões do Health Connect continuam sem prompt interativo e recebem dificuldade provisória 5 (marcada como estimada), evitando travar sincronização em segundo plano.
- Schema de dados atualizado para V5, mantendo migração dos dados existentes.
- Backup JSON com perfil e dados do jogador; reset com backup local, dupla confirmação e digitação de ZERAR.
- Versão Android e artefato do workflow atualizados para 5.0.0.

## Limites conhecidos desta entrega
Esta é uma primeira base V5 compilável, não a implementação integral de todo o roadmap discutido. O visual de avatar 3D, radar holográfico, loja/inventário avançados, fusão de títulos, economia/recompensas revisadas e revisão completa do fluxo de restauração/rollback ainda não estão implementados. O reset preserva uma cópia JSON local no armazenamento do app/navegador; faça também download e guarde o arquivo fora do aparelho.

A integração Health Connect permanece sujeita às permissões e aos tipos de dados fornecidos pelo Android/dispositivo. O projeto não acessa pontos proprietários do Google Fit.
