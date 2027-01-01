# Lab Windows — Usuários locais e permissões NTFS

Laboratório prático de suporte N1 feito em máquina virtual Windows 11 Pro (VirtualBox), em 27/12/2026.

## Objetivo

Simular um chamado comum de empresa: dois setores (Financeiro e RH) com pastas próprias, onde cada usuário acessa **somente a pasta do seu setor**.

## Cenário

- Usuários locais criados via `lusrmgr.msc`: `financeiro` e `rh`

![Usuários locais financeiro e Rh](imagens/usuarios-locais.jpg)
- Estrutura de pastas:
  - `C:\Empresa\Financeiro`
  - `C:\Empresa\Rh`

![Pastas Financeiro e Rh dentro de C:\Empresa](imagens/pasta-empresa.jpg)

## Configuração aplicada

Em cada pasta de setor (`Financeiro` e `Rh`):

1. **Desabilitar herança** de permissões (convertendo as herdadas em explícitas)
2. Remover os grupos **Usuários** e **Usuários autenticados** — são eles que liberam acesso para qualquer pessoa logada
3. Manter **Administradores** e **Sistema** (controle total)
4. Adicionar apenas o usuário do setor, com permissão **Modificar** (não Controle total — princípio do menor privilégio)

Na pasta-mãe `Empresa`: apenas **Ler / Listar conteúdo / Ler e executar** para os dois usuários, para que consigam atravessar até a própria pasta sem enxergar o conteúdo da pasta do outro setor.

## Problemas encontrados e resolvidos (troubleshooting)

1. **"Falha ao enumerar objetos no contêiner. Acesso negado"** — ao remover os grupos antes de adicionar o usuário do setor, perdi o acesso à própria pasta. Solução: retomar a posse em *Segurança Avançada → Proprietário → Alterar* (proprietário: Administradores), fechar e reabrir as propriedades. Lição: **adicionar o novo usuário antes de remover os grupos**.
2. **Conta desconhecida na lista de permissões** — um usuário criado com nome errado (`HR` em vez de `rh`) foi apagado e recriado; o registro antigo ficou como "Conta desconhecida" (SID órfão). Solução: remover a entrada e adicionar o usuário correto.
3. **Usuários barrados nas duas pastas** — a pasta-mãe `Empresa` não tinha permissão de passagem. Sem acesso a ela, ninguém chegava à própria pasta. Solução: liberar somente leitura/listagem na pasta-mãe.

## Testes (prova)

- Logado como **rh**: criou a pasta `Teste lab1` dentro de `C:\Empresa\Rh` ✅
- Logado como **financeiro**: entrou em `C:\Empresa\Financeiro` ✅ e foi **barrado** em `C:\Empresa\Rh` ("você não tem permissão para acessar esta pasta") ✅

![Usuário rh criando pasta na própria área](imagens/teste-rh-criou-pasta.jpg)

![Acesso negado à pasta do outro setor](imagens/acesso-negado.jpg)

## O que aprendi

- Diferença entre **Modificar** e **Controle total**, e por que dar só o necessário
- Como funciona a **herança** de permissões NTFS e quando desabilitá-la
- **Propriedade (ownership)** de pasta e como retomá-la como administrador
- Que a permissão da **pasta-mãe** afeta o acesso às subpastas
- `lusrmgr.msc` para gerenciar usuários e grupos locais

---

## Parte 2 — Permissões por grupo (evolução do lab)

Na mesma noite, refiz a estrutura do zero trocando a permissão **por usuário** por permissão **por grupo** — que é como se faz em empresa de verdade: a permissão fica no grupo, e quem entra ou sai do setor só muda de grupo, sem tocar nas pastas.

### O que mudou

1. Grupos locais criados via `lusrmgr.msc`: **GRP Financeiro** e **GRP RH**
2. Usuário `financeiro` adicionado ao GRP Financeiro; usuário `rh` ao GRP RH
3. Estrutura `C:\Empresa\Financeiro` e `C:\Empresa\RH` recriada
4. Em cada pasta de setor: herança desabilitada, **Administradores** e **Sistema** com controle total, e o **grupo do setor** com **Modificar**
5. Na pasta-mãe `C:\Empresa`: os dois grupos apenas com **Ler e executar / Listar conteúdo / Leitura** (passagem, sem mexer)

![Usuário financeiro dentro do GRP Financeiro](imagens/grp-financeiro-membro.jpg)

![Usuário Rh dentro do GRP RH](imagens/grp-rh-membro.jpg)

![GRP Financeiro com Modificar na pasta Financeiro](imagens/grp-financeiro-permissao.jpg)

![Segurança avançada da pasta Financeiro: só Administradores, Sistema e GRP Financeiro](imagens/grp-financeiro-avancado.jpg)

![Pasta-mãe Empresa: os dois grupos só com Ler e executar](imagens/empresa-grupos-leitura.jpg)

### Problema encontrado e resolvido

**"Não é possível salvar as alterações de permissão de Empresa. Acesso negado."** — ao tentar aplicar as permissões na pasta-mãe, o Windows barrou porque eu ainda não era o proprietário dela. Solução: *Segurança Avançada → Proprietário → Alterar* para **Administradores**, fechar e reabrir as propriedades, e só então aplicar as permissões dos grupos.

![Erro ao salvar permissões da pasta Empresa](imagens/erro-salvar-empresa.jpg)

### Testes (prova)

- Logado como **financeiro**: acessou a própria pasta e foi **barrado** na pasta RH ✅
- Logado como **rh**: acessou a própria pasta e foi **barrado** na pasta Financeiro ("você não tem permissão para acessar esta pasta") ✅

![Financeiro barrado na pasta do outro setor](imagens/acesso-negado-grupos-rh.jpg)

![RH barrado na pasta Financeiro](imagens/acesso-negado-grupos-financeiro.jpg)

### O que aprendi na Parte 2

- Permissão **por grupo** escala: funcionário novo entra no grupo e herda o acesso; quem sai, sai do grupo
- Grupo vazio não serve pra nada — o acesso só vale para quem é **membro**
- Alteração de associação a grupo só vale após **novo logon** do usuário
- Sem ser **proprietário** da pasta, nem administrador salva permissão — posse primeiro, permissão depois

## Parte 3 — Pasta compartilhada, reset de senha e conta bloqueada (1 jan 2027)

Continuação do lab na mesma VM: colocar a pasta `Empresa` na rede e simular os dois chamados mais clássicos de suporte — **usuário esqueceu a senha** e **conta bloqueada**.

### 1. Compartilhando a pasta Empresa na rede

Em *Propriedades de `C:\Empresa` → Compartilhamento*, a pasta foi compartilhada para acesso pela rede (proteção por senha ativa: só entra quem tem conta e senha na máquina).

![Pasta Empresa ainda não compartilhada, aba Compartilhamento](imagens/compartilhamento-empresa.jpg)

![Acesso pela rede: Rede → Empresa → RH](imagens/rede-empresa-rh.jpg)

### 2. O erro: vazamento de permissão por herança

Para os usuários atravessarem a pasta-mãe, `financeiro` e `Rh` receberam **Ler & executar** em `C:\Empresa` — mas aplicado a **"esta pasta, subpastas e arquivos"**. Resultado: a permissão desceu por herança para as subpastas e o **financeiro conseguiu entrar na pasta do RH**. Compartilhar a pasta não basta: quem manda no acesso final é a permissão NTFS, e herança mal configurada vaza acesso entre setores.

![Segurança avançada da Empresa: Ler & executar aplicado a subpastas e arquivos](imagens/seguranca-avancada-empresa.jpg)

Ao tentar remover o `financeiro` da pasta RH, o Windows barrou: **não dá para remover uma permissão herdada** — é preciso primeiro impedir a herança.

![Aviso do Windows: objeto herdando permissões do objeto pai](imagens/heranca-rh.jpg)

### 3. A correção

1. Em cada subpasta de setor: **Desabilitar herança** (convertendo as permissões herdadas em explícitas)
2. Remover o usuário/grupo do **outro setor** de cada subpasta
3. Conferir a coluna **"Herdado de"** — depois da correção, as entradas da pasta-mãe constam como **Nenhum** (explícitas, não herdadas)

![Segurança avançada da Empresa após a correção: entradas explícitas, Herdado de Nenhum](imagens/seguranca-empresa-final.jpg)

**Prova nos dois sentidos:** logado como `financeiro`, acesso à pasta RH **bloqueado** ✅; logado como `Rh`, acesso à pasta Financeiro **bloqueado** ✅.

### 4. Novo setor: TI

Criado o usuário local `Ti`, o grupo **GRP TI** e a pasta `C:\Empresa\TI`, seguindo o mesmo padrão dos outros setores (permissão por grupo, Sistema e Administradores mantidos).

![Propriedades da pasta TI: usuário Ti, GRP TI, Sistema e Administradores](imagens/pasta-ti.jpg)

### 5. Chamado: usuário esqueceu a senha (reset)

Procedimento de suporte, como administrador, via `lusrmgr.msc`:

1. Botão direito no usuário `financeiro` → **Definir senha** (senha temporária)
2. Nas propriedades do usuário, marcar **"O usuário deve alterar a senha no próximo logon"** — assim a senha temporária que o suporte definiu não fica valendo
3. Conferir **"A senha nunca expira"** e **"Conta bloqueada"** desmarcados, Aplicar e OK
4. Mesmo ajuste feito no usuário `Rh`

![Propriedades de financeiro: deve alterar a senha no próximo logon marcado](imagens/reset-senha-financeiro.jpg)

**Prova:** ao entrar como `financeiro`, o Windows exigiu a troca de senha antes de liberar o acesso; depois da troca, a área de trabalho abriu normalmente ✅.

### 6. Chamado: conta bloqueada

Primeiro, a regra que faz a conta travar, em `secpol.msc` → *Políticas de conta → Política de bloqueio de conta*:

- **Limite de bloqueio de conta:** 3 tentativas de logon inválidas
- **Duração do bloqueio de conta:** 10 minutos
- **Zerar contador de bloqueios de conta após:** 10 minutos

![Política de bloqueio de conta: 3 tentativas, duração de 10 minutos](imagens/politica-bloqueio.jpg)

**Prova:** errando a senha do `financeiro` de propósito, a conta bloqueou e a tela de logon passou a recusar o acesso ("A conta referenciada está bloqueada no momento...") ✅.

![Tela de logon: conta financeiro bloqueada](imagens/conta-bloqueada.jpg)

**Desbloqueio (procedimento de suporte):** como administrador, `lusrmgr.msc` → Usuários → propriedades do `financeiro` → desmarcar **"Conta bloqueada"** → Aplicar e OK. Conta destravada sem precisar esperar os 10 minutos ✅.

### O que aprendi na Parte 3

- Compartilhamento de rede e permissão NTFS são **duas camadas**: o acesso final é o mais restritivo das duas
- Permissão na pasta-mãe aplicada a **subpastas** desce por herança e pode vazar acesso entre setores — conferir sempre a coluna **"Aplicável a"** e **"Herdado de"**
- Permissão **herdada não se remove**: primeiro desabilita a herança, depois remove
- Reset de senha de suporte termina com **troca obrigatória no próximo logon**, para a senha temporária não ficar conhecida pelo suporte
- Conta bloqueada se resolve na origem: política em `secpol.msc` define quando trava; o desbloqueio manual é desmarcar **"Conta bloqueada"** no `lusrmgr.msc`
