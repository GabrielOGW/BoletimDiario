# Boletim de Set: especificação para o Claude Code

Sistema web de boletins de set com takes sincronizados entre **Câmera, Som e Continuidade**,
para produtoras brasileiras.

"Boletim de Set" é um nome provisório. Mantenha-o em uma única constante de configuração.

> ## Decisões do proprietário — `2026-12-23` — prevalecem sobre o texto abaixo
>
> Registradas em [ADR-044](decisions.md#adr-044--a-spec-do-boletim-de-set-entra-pela-arquitetura-que-existe).
> Onde o texto original contradiz estas decisões, valem as decisões; os trechos afetados estão
> marcados com **[→ D-n]**.
>
> | #   | Decisão                                                                                                                                                                    |
> | --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> | D-1 | **Manter Neon + Drizzle + Better Auth + polling.** Sem Supabase e sem RLS (vale o ADR-038). O isolamento entre produções é garantido no servidor e **provado por testes**. |
> | D-2 | **Manter a resolução de conflitos atual**, com escolha do usuário (compare-and-set por campo, ADR-018/020) — não "vence a última".                                         |
> | D-3 | **Manter o plano ligado à diária e a exclusão lógica**, acrescentando motivo e restauração.                                                                                |
> | D-4 | **Número do take inteiro + sufixo opcional** ("PU"), e o sufixo entra na identidade do take.                                                                               |
> | D-5 | **Não trocar o formato dos IDs existentes.** O hash atual tem ~120 bits efetivos; zeros à esquerda são tratados na entrada, sem mudar IDs já gravados (ADR-044).           |
> | D-6 | **Manter intactos os boletins locais sem conta** (Câmera, Som e Continuidade locais — ADR-043).                                                                            |
> | D-7 | **Evoluir `/producoes` e `/p/...`, sem substituir.** Os dados do Neon são reais: **só migrações aditivas**.                                                                |
> | D-8 | **Manter o idioma atual do código** (pt-BR em identificadores, comentários e commits; tabelas já em inglês).                                                               |
>
> ### Ordem de trabalho (substitui as fases da seção 10)
>
> | Etapa | Escopo                                                                                                                                                                        |
> | ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
> | A     | Rodar `test:db`, `test:sync` e `test:e2e` num **banco de teste separado** (nunca o de produção) e corrigir falhas; testes de isolamento entre produções e de membro removido. |
> | B     | Avaliação do take (bom / reserva / não vale), sufixo, "Corrigir número" e wild tracks — o que faltar.                                                                         |
> | C     | Conferência, encerramento e reabertura da diária, sem perder alterações offline atrasadas.                                                                                    |
> | D     | PDF com numeração de páginas e cabeçalho de tabela repetido; CSV com BOM e proteção contra fórmulas.                                                                          |
> | E     | Convidado sem conta e QR code.                                                                                                                                                |
> | F     | Piloto em diária real.                                                                                                                                                        |
>
> Uma branch curta por etapa, a partir da `main`, integrada depois de aprovada.

## 0. Como trabalhar com este documento

- Leia o documento inteiro antes de escrever código.
- Execute uma fase por vez, na ordem da seção 10 **[→ ordem A–F acima]**. Ao fim de cada fase,
  rode os testes, resuma o que mudou e espere minha aprovação.
- Se algo aqui contradisser o código existente ou estiver ambíguo, pergunte. Não presuma.
- Não adicione funcionalidades fora do escopo (seção 2).
- Interface, mensagens de erro e documentos exportados em português do Brasil. Código, tabelas e
  commits em inglês **[→ D-8: mantém-se o idioma atual do código]**.

## 1. Etapa inicial: repositório

> **Executada em `2026-12-23`.** As três branches antigas estavam inteiras na `main` (0 commits
> fora dela, sem PR aberto, sem worktree); foram descartadas sem tags, por decisão do
> proprietário.

As branches antigas serão descartadas. Todo o trabalho parte da `main`.

1. Rode `git status`. Se houver alterações não salvas, **pare e me mostre**.
2. Rode `git fetch --all --prune`, depois `git switch main` e `git pull --ff-only`. Se o pull
   falhar, pare e me avise.
3. Liste todas as branches locais e remotas, exceto a `main`, com: último commit, data,
   quantidade de commits fora da `main` e se há pull request aberto ou worktree em uso.
4. **Mostre a lista e espere minha confirmação única** antes de apagar.
5. Após a confirmação, crie uma tag de segurança para cada branch com commits fora da `main`,
   inclusive quando a versão local e a remota forem diferentes: `archive/<nome-da-branch>`.
   Envie as tags ao remoto e confirme que chegaram.
6. Apague as branches antigas, locais e remotas. Nunca apague a `main` nem reescreva o
   histórico dela.
7. Não copie nem reaproveite código das branches descartadas, a menos que eu peça.
8. Analise a `main` e me diga: stack, o que já funciona, o que pode ser aproveitado e o que
   conflita com este documento. Não apague código da `main` sem aprovação.
9. Crie a branch `feat/fase-1-fundacao` a partir da `main` **[→ uma branch curta por etapa A–F]**.

## 2. Escopo

### Problema

Câmera, som e continuidade anotam os mesmos takes separadamente. Surgem divergências de
numeração, retrabalho no fim da diária e informação incompleta para a montagem.

### Proposta

O take é criado uma vez e aparece para todos. Cada departamento preenche apenas a sua parte,
mesmo sem internet. No fim da diária, o sistema gera os boletins.

### Dentro da versão 1

- Projetos, diárias, cenas, planos e takes
- Registros de Câmera, Som e Continuidade
- Funcionamento offline e sincronização
- Entrada na equipe por código ou QR code
- Alertas de divergência entre departamentos
- Exportação em PDF e CSV

### Fora da versão 1

- Pagamento e cobrança dentro do sistema
- Aplicativos nas lojas da Apple e do Google
- Leitura automática de metadados de câmeras ou gravadores
- Sincronização direta entre celulares sem internet
- Ordem do dia, decupagem de roteiro, orçamento e check-in de equipamentos
- Exportação ALE, EDL ou XML
- Recursos de inteligência artificial

## 3. Usuários e permissões

| Papel         | Pode fazer                                                                                 |
| ------------- | ------------------------------------------------------------------------------------------ |
| Administrador | Criar projeto e diárias, gerenciar equipe, corrigir qualquer registro, encerrar e exportar |
| Câmera        | Criar cena, plano e take; editar registros de câmera                                       |
| Som           | Criar cena, plano e take; editar registros de som                                          |
| Continuidade  | Criar cena, plano e take; editar registros de continuidade e a avaliação do take           |
| Leitura       | Ver tudo e exportar                                                                        |

Regras:

- Uma pessoa pode ter mais de um departamento no mesmo projeto.
- Todos os membros veem os registros de todos os departamentos.
- O administrador entra com conta por e-mail.
- Convidados entram com código ou QR code, nome e departamento, sem criar senha. Use login
  anônimo do Supabase **[→ D-1: login anônimo do Better Auth; etapa E]**.
- O administrador pode remover um membro e gerar outro código, invalidando o anterior.
- As permissões devem ser aplicadas no banco por Row Level Security (RLS), não apenas na
  interface **[→ D-1: aplicadas no servidor, provadas por testes; sem RLS]**.

## 4. Stack

**[→ D-1: a stack da `main` é mantida — Neon + Drizzle + Better Auth + polling.]**

Use o que já existir na `main` se for compatível. Se não houver base aproveitável:

- Next.js (App Router), TypeScript estrito e Tailwind CSS
- Supabase: Postgres, Auth, Realtime e Storage
- PWA com service worker
- IndexedDB via Dexie para dados locais
- Zod para validação
- Vitest para testes unitários e Playwright para testes de ponta a ponta
- Hospedagem na Vercel

Use versões estáveis atuais e consulte a documentação oficial antes de configurar PWA, Auth
anônimo e RLS. Não coloque segredos no repositório nem exponha a chave `service_role` no
navegador.

## 5. Modelo de dados

**[→ D-3, D-4, D-5, D-7: o modelo da `main` evolui por migrações aditivas; os nomes abaixo
são referência, não renomeações.]**

Todas as tabelas têm `id` (UUID), `created_at`, `updated_at`, `created_by` e `updated_by`.
Todas as tabelas de conteúdo têm também `project_id`, para simplificar a RLS.

### Estrutura

- **projects**: `name`, `production_company`, `director`, `dop`, `default_fps`, `timezone`,
  `status`
- **project_members**: `user_id`, `display_name`, `departments[]`, `role`, `removed_at`
- **project_invites**: `code_hash`, `expires_at`, `revoked_at`
- **shooting_days**: `day_number`, `date`, `location`, `status` (`open` ou `closed`)
- **cameras**: `label` (A, B, C), `model`, `default_settings`
- **scenes**: `label` (texto: "12", "12A")
- **setups** (planos): `scene_id`, `label`, `description` **[→ D-3: o plano continua ligado à
  diária]**
- **takes**: `setup_id`, `shooting_day_id`, `label` (texto: "1", "2", "3PU"), `slated_at`,
  `cancelled_at`, `cancel_reason` **[→ D-4: número inteiro + sufixo; D-3: exclusão lógica com
  motivo e restauração]**

### Registros por departamento

- **camera_records**, um por take e câmera: `camera_id`, `card`, `clip`, `lens`, `t_stop`,
  `iso`, `shutter`, `white_balance`, `filters`, `fps`, `resolution`, `codec`,
  `focus_distance`, `timecode_in`, `issues`, `notes`
- **sound_records**, um por take: `file_name`, `sound_roll`, `timecode_in`, `sample_rate`,
  `bit_depth`, `is_mos`, `issues[]`, `notes`
- **sound_tracks**: `sound_record_id`, `track_number`, `source`
- **wild_tracks**: `shooting_day_id`, `scene_id` opcional, `file_name`, `description`, `notes`
- **continuity_records**, um por take: `rating` (`good`, `hold`, `ng` ou vazio),
  `duration_seconds`, `action_notes`, `dialogue_notes`, `continuity_notes`
- **continuity_photos**: `take_id`, `storage_path`, `caption`
- **change_log**: `table_name`, `record_id`, `user_id`, `changes`, `client_time`,
  `server_time` **[→ D-2: o histórico de conflito continua sendo o `syncConflict` com escolha
  do usuário; `sync_log` já registra o que mudou]**

### Identidade do take

Dois celulares offline podem criar o mesmo take. Para que virem um único registro:

- Gere IDs determinísticos com UUID v5 **[→ D-5: mantém-se o `deriveId` atual]**:
  - cena = projeto + rótulo normalizado
  - plano = cena + rótulo normalizado
  - take = plano + rótulo normalizado
  - registro de câmera = take + câmera
  - registros de som e continuidade = take + departamento
- Normalização: remover espaços nas pontas, converter para maiúsculas e remover zeros à
  esquerda da parte numérica **[→ D-5: aplicada na entrada, sem alterar IDs gravados]**.
- Use inserções idempotentes. Criar o mesmo take duas vezes resulta em um só.
- Se dois aparelhos criarem o mesmo take em diárias diferentes, não sobrescreva em silêncio:
  gere um alerta para o administrador.
- O rótulo não é editável depois de criado. A ação "Corrigir número" move os registros para o
  take correto, em uma única operação no servidor. Se o destino já tiver dados, mostre os dois e
  peça uma escolha.
- Não apague takes. Cancele com motivo e permita restaurar.

## 6. Funcionamento offline e sincronização

Este é o requisito central. **A interface lê e grava no banco local. O servidor é sincronizado
depois.**

1. Toda ação é gravada no IndexedDB, junto com uma entrada em uma fila de envio, na mesma
   transação.
2. A fila envia operações na ordem em que foram criadas, com ID único, para que repetições não
   dupliquem dados.
3. Envie somente os campos alterados, nunca o registro inteiro.
4. Tente sincronizar ao abrir o app, ao voltar para a tela, ao recuperar conexão e
   periodicamente enquanto ele estiver aberto. **Não dependa de Background Sync**, pois o
   Safari no iPhone não oferece suporte confiável.
5. Após reconectar, busque tudo o que mudou desde a última sincronização. O Realtime serve para
   atualizações rápidas, não como garantia de entrega **[→ D-1: polling, sem Realtime]**.
6. Se dois membros alterarem o mesmo campo, vale a última alteração recebida pelo servidor. A
   anterior fica no `change_log` **[→ D-2: o conflito é mostrado e o usuário escolhe]**.
7. Erros temporários são repetidos com espera crescente. Erros permanentes aparecem para o
   usuário e não bloqueiam o restante da fila.
8. Mostre sempre o estado: "Sincronizado", "X alterações pendentes", "Sem internet" ou "Erro ao
   enviar".
9. Antes de sair da conta ou limpar dados com pendências, avise e ofereça exportar um backup
   local em JSON.
10. Solicite armazenamento persistente e oriente a instalação na tela inicial.
11. Atualizações do app não podem apagar a fila nem os dados locais. Teste as migrações do banco
    local.

Limitação que a interface deve deixar clara: sem internet, cada pessoa continua anotando, mas
só vê as novidades dos outros quando ambos reconectarem.

## 7. Funcionalidades e critérios de aceite

### F1. Projeto e equipe

- O administrador cria um projeto e uma diária em uma tela curta.
- O sistema gera um código difícil de adivinhar e um QR code.
- Tentativas de código são limitadas no servidor.
- **Aceite:** um convidado entra no projeto e vê a diária sem criar senha. Um membro removido
  perde o acesso no servidor.

### F2. Tela da diária

- Mostra cena, plano e take atuais em destaque.
- Botão grande **"Próximo take"**, que cria o take seguinte no mesmo plano.
- Ações para novo plano, nova cena e pickup.
- Lista dos takes com indicador de preenchimento por departamento.
- **Aceite:** criar o próximo take exige um toque e responde localmente em menos de 200 ms em
  um celular intermediário.

### F3. Câmera

- Cada novo take repete as configurações do anterior da mesma câmera.
- O número do clipe avança automaticamente e pode ser corrigido.
- Suporta várias câmeras no mesmo take.
- Troca de cartão em uma ação própria.
- **Aceite:** se nada mudou, o assistente não precisa digitar nada além de confirmar o take.

### F4. Som

- Repete a configuração de canais do take anterior.
- Marcação rápida de MOS e problemas comuns: avião, vento, trânsito, ruído de roupa,
  interferência e outro.
- Registro de wild tracks e room tone sem vínculo obrigatório com um take.
- **Aceite:** o técnico registra um take com problema em até três toques.

### F5. Continuidade

- Avaliação rápida: bom, reserva ou não vale.
- Cronômetro para duração, com edição manual.
- Notas de ação, diálogo e continuidade.
- Fotos comprimidas no aparelho e enviadas quando houver conexão.
- **Aceite:** a avaliação aparece para os outros departamentos conectados em até 2 segundos em
  rede normal **[→ D-1: com polling, o prazo é o da cadência adaptativa (10 s em atividade);
  a meta de 2 s exige revisão quando chegar a etapa B]**.

### F6. Conferência e encerramento

Antes de encerrar a diária, liste:

- takes sem registro de algum departamento;
- clipe ou arquivo de som repetido;
- diferença de timecode acima do limite configurado, comparada somente quando os dois valores
  existirem;
- takes sem avaliação;
- alterações pendentes neste aparelho.

O administrador pode encerrar mesmo com alertas, após confirmar. A diária encerrada fica somente
para leitura e pode ser reaberta pelo administrador. Alterações offline que chegarem depois do
encerramento não podem ser perdidas: coloque-as em uma lista para o administrador aprovar.

**Aceite:** cada alerta leva ao take correspondente.

### F7. Exportação

- PDF de Câmera, por câmera e cartão
- PDF de Som, por rolo de som
- PDF de Continuidade, por cena e plano
- PDF geral da diária
- CSV único para a montagem, em UTF-8 com BOM, uma linha por take e câmera
- Cabeçalho com projeto, produtora, diária, data, diretor e direção de fotografia
- PDF em A4, com numeração de páginas e cabeçalho de tabela repetido
- Neutralizar no CSV os valores que uma planilha possa interpretar como fórmula

**Aceite:** uma diária com 150 takes é exportada sem cortar textos, perder acentos ou omitir
takes. Takes cancelados aparecem identificados.

## 8. Interface

- Projete primeiro para celular, a partir de 360 px, e adapte para tablet.
- Tema escuro por padrão, discreto no set, com alternativa clara para uso ao sol.
- Botões com pelo menos 48 px e principais ações ao alcance do polegar.
- Não use somente cor para indicar estado.
- Teclado numérico nos campos numéricos.
- Sem sons e sem animações chamativas.
- Desfazer para ações rápidas.
- Evite janelas de confirmação, exceto em ações difíceis de reverter.
- Bloqueie o zoom involuntário em campos usando fonte de pelo menos 16 px, sem desativar o zoom
  de acessibilidade.

## 9. Segurança e privacidade

- RLS ativa em todas as tabelas e testada com usuários de projetos diferentes **[→ D-1:
  isolamento no servidor, testado com usuários de produções diferentes — etapa A]**.
- Fotos em bucket privado, acessadas por URLs temporárias.
- Não registrar conteúdo de roteiro, notas ou fotos em logs e ferramentas de análise.
- Coletar apenas os dados pessoais necessários.
- Permitir exportar e excluir um projeto, com confirmação pelo nome.
- Validar no servidor todos os dados recebidos.
- Documentar o procedimento de backup e restauração.

Antes da venda, os termos de uso, a política de privacidade e a adequação à LGPD precisam de
revisão profissional.

## 10. Fases

**[→ substituídas pela ordem A–F no topo deste documento.]**

### Fase 1: fundação

Limpeza do repositório, análise da `main`, configuração do projeto, esquema do banco, RLS, login,
projetos, diárias e convites.

**Pronta quando:** testes comprovarem que um projeto não acessa dados de outro.

### Fase 2: take offline

IndexedDB, fila de envio, sincronização, IDs determinísticos, tela da diária e estados de
conexão.

**Pronta quando:** o cenário principal da seção 11 passar.

### Fase 3: departamentos

Registros de Câmera, Som e Continuidade, várias câmeras, fotos e wild tracks.

**Pronta quando:** três usuários registrarem a mesma diária simultaneamente.

### Fase 4: fechamento

Conferência, encerramento, PDFs e CSV.

**Pronta quando:** uma diária simulada com 150 takes for exportada e conferida.

### Fase 5: piloto

Instalação como PWA, dados de demonstração, guia de uma página, monitoramento de erros sem
conteúdo sensível e correções de usabilidade.

**Pronta quando:** o sistema puder ser usado em uma diária real, com o boletim em papel como
backup.

## 11. Testes obrigatórios

### Cenário principal

1. Três aparelhos entram no projeto: Câmera, Som e Continuidade.
2. Todos ficam sem internet.
3. Câmera e Som criam, separadamente, cena 12, plano A, take 1.
4. Cada departamento preenche a sua parte.
5. Os aplicativos são fechados e reabertos ainda sem internet.
6. A conexão volta em momentos diferentes.
7. **Resultado:** existe um único take, com os três registros completos e sem perda.

### Outros cenários

- Mesma operação enviada duas vezes
- Conexão interrompida durante o envio
- Dois assistentes alterando campos diferentes e o mesmo campo
- Correção de número com destino vazio e com destino preenchido
- Diária encerrada enquanto um aparelho está offline
- Membro removido enquanto está offline
- Sessão expirada durante a gravação
- Atualização do app com alterações pendentes
- Foto grande em conexão lenta
- Tentativa de acesso a outro projeto

Simule Safari e Chrome móvel no Playwright. Ao fim das fases 2 e 5, entregue também um roteiro
curto de teste manual, pois a simulação não substitui iPhone e Android reais.

## 12. Definição de pronto

- Testes, lint, verificação de tipos e build passando
- Migrações do banco versionadas e reproduzíveis
- Critérios de aceite verificados
- README com instalação, variáveis de ambiente e publicação
- `CLAUDE.md` atualizado com comandos, arquitetura e decisões, sem duplicar este documento
- Nenhum dado de demonstração em produção

## 13. Decisões que dependem de mim

Pergunte quando a fase precisar delas. Não bloqueie as anteriores.

- Nome e identidade visual
- Tolerância para diferença de timecode
- Padrão de nomes de clipes por modelo de câmera
- Quem assina os boletins e se a assinatura é necessária
- Tempo de retenção dos projetos
- Formato de cobrança depois do piloto

## 14. Primeira resposta esperada

Não escreva código ainda. Responda com:

1. o resultado da análise do repositório;
2. a lista de branches que serão arquivadas e apagadas;
3. o que será aproveitado da `main`;
4. dúvidas que impedem a fase 1;
5. o plano da fase 1.
