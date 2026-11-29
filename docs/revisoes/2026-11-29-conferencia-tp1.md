# Registro de conferência da entrega do TP1

- Data: 29/11/2026 (America/Sao_Paulo).
- Responsável pela solicitação e pelo registro: Giuliano Libanio Beghini Percope, [@GiulianoLBP](https://github.com/GiulianoLBP).
- Execução da conferência e preparação do registro: assistidas por Codex.
- Referência auditada: `8401f1439fab0a13f2ca3b59b57c484b1cad24ad` (`main` no momento da conferência).
- Branch deste registro: `docs/revisao-entrega-tp1`.
- Pacote auditado: `Acervo_TP1_Completo.zip`.
- SHA-256 do pacote: `54bd7624a52a2f89c65dbf88a22a1afcc46c6b0b617a2b8b342f525dfbc0b815`.

## Parecer técnico

Os quatro entregáveis exigidos estão presentes. A divergência entre o ZIP e o GitHub apontada na primeira conferência foi resolvida: os 112 arquivos versionados do repositório empacotado coincidem com a referência auditada, desconsiderando apenas CRLF/LF; os commits das tags e os documentos também estão alinhados.

A nova compilação e os 115 testes executados diretamente sobre o repositório extraído deste pacote passaram. O resultado da conferência é favorável nos requisitos técnicos verificados, com as ressalvas de processo e os limites registrados abaixo. Este registro documenta a conferência técnica assistida; a decisão formal do CCB e a aprovação de um Pull Request devem constar dos respectivos registros no GitHub.

## Entregáveis e rastreabilidade

| Verificação | Resultado |
|---|---|
| Plano de Gerenciamento de Configuração | PDF de 23 páginas, igual ao de `docs/` e ao incluído no ZIP do repositório; contempla as seções do modelo fornecido. |
| Repositório | ZIP com histórico Git, `HEAD` igual a `8401f14`, sem diferenças nos 112 arquivos versionados. |
| Linha de base `v1.0.2` | Tag aponta para `2f48c3a9e4115e4fa6859423fa9d91fedc93be48`, igual ao GitHub. |
| Linha de base `v1.0.3` | Tag aponta para `a9a291a96eb4f07e44cd6ddad12f580a03aecf81`, igual ao GitHub. |
| Código do pipeline | Os arquivos do ZIP de scripts coincidem com os do repositório, incluindo o rótulo de origem do Dockerfile. |
| Slides | PDF com 15 slides; hashes e métricas nos slides 5, 10, 11 e 13 alinhados ao plano; lições aprendidas no slide 14. |
| Roteiro e notas | Previsão de fala de 9min15s. Roteiro, notas do PPTX e guia usam aproximadamente 4 minutos para o pipeline da execução histórica 1.0.3. |
| Pacote para Canvas | `Entrega_TP1_Acervo.zip` contém os quatro entregáveis; os arquivos são idênticos aos correspondentes no pacote externo. |

## Validação executada

Os comandos foram executados sobre uma extração separada do repositório do ZIP, preservando a pasta de trabalho e a branch do registro.

| Verificação | Resultado |
|---|---|
| Porte mínimo | 36 arquivos Java de produção e 99 métodos públicos, excluindo declarações de records e construtores. |
| Build e testes de unidade | `./mvnw -B -ntp clean verify`: 79 testes de unidade aprovados. |
| Testes de integração | Mesmo comando: 24 testes de integração aprovados. |
| Cobertura JaCoCo | 357 de 358 linhas cobertas: 99,72%; `AcervoApplication` excluída conforme `pom.xml`. |
| Empacotamento Docker | Imagem construída com sucesso pelo Dockerfile original a partir do JAR produzido no build. |
| Inicialização | Aplicação e PostgreSQL 17 iniciados pelo Compose original em projeto temporário, ambos saudáveis. |
| Smoke test | `deploy/smoke-test.sh` aprovado para a versão `1.0.0-SNAPSHOT`. |
| Aceitação | 12 cenários Cucumber aprovados contra a aplicação em Docker, com versão e commit esperados informados explicitamente. |

Não houve falhas, erros ou testes ignorados nas três suítes. Os resultados estruturados e as identificações dos artefatos estão em [evidencias/2026-11-29-validacao-tp1.json](evidencias/2026-11-29-validacao-tp1.json).

Comandos de referência:

```bash
./mvnw -B -ntp clean verify
docker build -t acervo-conferencia:zip54bd762 \
  --build-arg VERSAO=1.0.0-SNAPSHOT \
  --build-arg COMMIT=8401f1439fab0a13f2ca3b59b57c484b1cad24ad .
# Inicialização pelo deploy/docker-compose.yml em projeto temporário,
# configurando imagem, versão, ambiente, porta e senha do banco.
./mvnw -B -ntp -f acceptance-tests/pom.xml clean test \
  -Dacervo.baseUrl=http://localhost:18081 \
  -Dacervo.versaoEsperada=1.0.0-SNAPSHOT \
  -Dacervo.commitEsperado=8401f1439fab0a13f2ca3b59b57c484b1cad24ad
deploy/smoke-test.sh http://localhost:18081 1.0.0-SNAPSHOT
```

No Windows, o build foi executado por `mvnw.cmd` com JDK 17. Os parâmetros do ambiente temporário são próprios da conferência; não representam uma nova release do projeto.

## Ressalvas que permanecem

1. **Revisão por integrante e CCB:** a [issue #1](https://github.com/SthelTorres/acervo-gerencia-configuracao/issues/1) registra pendência de inclusão dos colaboradores; o [PR #3](https://github.com/SthelTorres/acervo-gerencia-configuracao/pull/3) ainda está aberto, com revisão pendente. O `CODEOWNERS` contém apenas `@SthelTorres`. A [issue #2](https://github.com/SthelTorres/acervo-gerencia-configuracao/issues/2) ainda precisa da decisão do CCB. O pacote novo reconhece essas pendências no `LEIA-ME.md`.
2. **Build verde antes do merge:** a consulta à `main` indica proteção ativa, mas sem verificações de status obrigatórias (`required_status_checks.enforcement_level=off`, sem contextos). O pipeline monitora `main`, portanto sua configuração atual não demonstra validação obrigatória em PR antes da integração. Alinhar essa afirmação do plano e do slide 6 à prática, ou implementar e exigir a verificação prévia.
3. **Origem local do GoCD:** os materiais usam `/repos/acervo`, montado a partir do clone local. Um merge feito apenas no GitHub precisa chegar a esse clone para ser detectado. O `LEIA-ME.md` atualizado esclarece esse comportamento.
4. **Tag Git e aprovação:** a tag Docker `producao` e as notas são publicadas pelo pipeline; a tag Git de linha de base é criada manualmente por `scripts/criar-baseline.sh`. As capturas com `anonymous` e as notas com `GO_TRIGGER_USER=changes` não comprovam a identidade do aprovador do CCB. Distinguir esses passos na apresentação e registrar a decisão humana na issue.

## Limites

- Não foi feita uma nova execução completa no servidor GoCD nem um novo commit na `main` para provocar o disparo. O encadeamento e o disparo foram revisados no código e nas evidências históricas do plano.
- Rollback por falha, restauração do banco, votação do CCB, envio ao Canvas e duração real da apresentação não foram exercitados.
- A exclusividade do projeto entre equipes depende da organização da turma.
- O commit que adiciona este registro é posterior ao pacote auditado e não altera a referência da conferência. Se a entrega final precisar incluir este registro, gerar um novo ZIP após a integração e registrar seu novo hash.

## Como registrar a revisão no GitHub

1. Publicar esta branch e abrir um PR para incluir o relatório e as evidências no histórico do projeto. Vincular a solicitação de mudança correspondente antes da integração.
2. Outro integrante revisa o PR deste registro. A autoria de um commit documenta a contribuição, mas não substitui uma revisão independente.
3. Para revisar o PR de outro integrante, como o PR #3, acessar **Files changed → Review changes**, escrever o parecer e selecionar **Comment**, **Approve** ou **Request changes** conforme o resultado. A aprovação fica associada à conta e ao commit efetivamente revisado.
4. Registrar na issue a decisão do CCB, quando aplicável. Não confundir a aprovação da mudança com a aprovação do lançamento em produção.

Referência de uso: [documentação oficial do GitHub sobre revisão de Pull Requests](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-proposed-changes-in-a-pull-request).
