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
