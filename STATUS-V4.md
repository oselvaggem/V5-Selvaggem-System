# STATUS — Selvaggem System V4 (pacote corrigido para continuidade)

## O que está presente neste pacote

- Projeto Android completo com estrutura de diretórios preservada.
- Interface V4 em `app/src/main/assets/index.html`.
- Projeto Kotlin + WebView.
- Integração Health Connect implementada no código.
- Worker de sincronização com WorkManager.
- Armazenamento nativo e ponte JavaScript/Android.
- Backup/importação e estrutura de migração V3 → V4.
- Workflow GitHub Actions para compilar o projeto diretamente, sem precisar guardar um ZIP dentro do repositório.

## Ajustes de compilação incorporados neste pacote

- Android Gradle Plugin: `8.9.1` (antes `8.7.3`).
- `compileSdk`: `36` (antes `35`).
- Health Connect Client: `1.1.0` (mantido).
- Gradle: `8.11.1` no workflow (antes `8.9`).
- Java: `17`.
- Android SDK instalado pelo workflow: API 36 e Build Tools 36.0.0.
- `minSdk`: `28` (mantido).
- `targetSdk`: `35` (mantido).

Esses ajustes correspondem aos erros de compatibilidade reportados pelo GitHub Actions: a dependência Health Connect 1.1.0 exige compile SDK 36 ou superior e Android Gradle Plugin 8.9.1 ou superior.

## Resultado de compilação já observado

A usuária informou que uma execução do GitHub Actions ficou verde depois de o workflow extrair o ZIP do projeto, aplicar as atualizações de versões e executar `assembleDebug`.

Este pacote foi atualizado para incorporar essas versões diretamente nos arquivos do projeto e inclui um workflow simplificado que compila o projeto sem a etapa de extrair um ZIP interno.

**Importante:** o workflow simplificado incluído neste pacote ainda precisa ser executado no GitHub para confirmar a compilação a partir desta estrutura limpa. A execução verde anterior não prova, por si só, que o APK foi instalado ou testado no aparelho.

## Ainda não validado em dispositivo real

- Instalação e abertura do APK no Android.
- Funcionamento visual e regressões em relação à V3.
- Permissões e leitura real de sessões do Health Connect.
- Sincronização real em segundo plano.
- Notificações no dispositivo.
- Deduplicação com sessões reais e repetidas.
- Persistência após encerramento/reinício.
- Migração com backup real da V3.
- Compatibilidade de fontes de dados específicas.

## Próxima prioridade

1. Analisar este código e comparar com a V3 original.
2. Conferir bugs relatados pela usuária e novas funcionalidades desejadas.
3. Corrigir sem remover recursos existentes.
4. Executar o workflow incluído.
5. Instalar e testar o APK em Android real.

Não marcar funcionalidades como validadas sem teste correspondente.


## Revisão incremental (base V4)
- [x] Intervalo periódico solicitado alterado de 60 para 30 minutos. A execução real continua sujeita às restrições do Android.
- [x] Agendamento existente atualizado para receber a nova periodicidade.
- [x] Notificações de sessões do Health Connect passam a abrir a Activity principal ao toque.
- [ ] Build Android e teste em aparelho: pendentes de execução no GitHub Actions/dispositivo.

- [x] Corrigido o formato de data usado pelo painel diário: agora coincide com o formato ISO salvo pelo Health Connect, atualizando XP e registros de hoje.
- [x] Texto de contagem de missão atualizado para “Feita: X vezes”.
