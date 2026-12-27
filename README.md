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
