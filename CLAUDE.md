# Controle Geral (antes "Controle GLP")

Páginas estáticas publicadas na Vercel em https://controle-geral-mann-exata.vercel.app/ (o endereço antigo controle-glp.vercel.app continua funcionando; publica sozinha a cada envio para o GitHub). O endereço raiz abre o **Controle Geral** (`painel.html`) pelo redirecionamento do `vercel.json`.

- `painel.html`: Controle Geral (página inicial): custos, quilometragem, utilização, manutenção, tratamentos HT, suportes e Configurações (usuários, operadores, veículos).
  - Agendamento HT (`painel.html`, `#/agendamento`) tem as abas Agenda do dia, Semana, **Rota da semana** (percurso de um veículo na semana, com mapa e ordem sugerida) e **Orçamento** (proposta do tratamento HT: tratamento separado das despesas adicionais; distância e pedágios calculados da sede de Curitiba ou Londrina até o cliente; desconto em % ou R$; a proposta sai como arquivo HTML completo, salvo na pasta escolhida pelo navegador ou impresso em PDF, sem gravar no banco). A proposta tem 2 páginas A4 fixas (`.pg` em `htoDocumento`), mostra um único credenciamento MAPA (765 ou 649, escolhido no formulário) e junta as despesas adicionais numa linha só. A foto é `ht-proposta-capa.jpg` (raiz do repositório).
- `index.html`: Controle GLP e Dedetização (OS). Abre dentro do Controle Geral (iframe, `?embed=1`) e usa a mesma sessão; `#ordemservico` mostra só a Dedetização e o resto só o Controle GLP.
- `operadores.html` (`/operadores`): sistema dos operadores (tablets Android). Operador (`usuarios_painel.tipo='operador'`) vê só os tratamentos do veículo vinculado a ele e só o que o administrador publicou (hoje e amanhã): comunicado PDF, rota, foto da carga, arquivo `SECnnn.TRT`/`.HST` do pendrive (lê só o cabeçalho: ciclo, início, fim) e fotos dos carimbos. Administrador (`tipo='admin'`) cria operadores, vincula operador↔veículo, publica a programação (snapshot do Agendamento HT em `op_publicacao`), anexa os PDFs (`op_comunicados`) e acompanha. Tabelas `op_*` e funções `op_*` criadas por `PainelAutomacao\operadores_banco.py`. Arquivos entram em `arquivos_painel` (tipos `op_carga`, `op_carimbo`, `op_trt`, `op_hst`) e o `sincronizar_drive.py` copia para o OneDrive. Despesas (nota fiscal) ainda abrem a tela de lançamento do `painel.html`.
- Banco: Supabase `vjbyyjfmilmeyzeiinxf`. Cada pessoa tem login e senha próprios (cadastrados em Configurações) e o banco libera só as abas permitidas (RLS). Não existe mais login único da equipe.
- O Controle de Curvas saiu daqui e tem repositório e link próprios: github.com/felipe10trentini-oss/controle-curvas → https://controle-curvas.vercel.app/. O `vercel.json` redireciona o endereço antigo `/curvas.html` para lá; não recriar `curvas.html` neste repositório.

## Dois computadores mexem neste projeto

O GitHub é a cópia oficial. Para um computador nunca apagar o trabalho do outro:

1. **Antes de qualquer alteração:** `git pull` (se a pasta não existir, `git clone https://github.com/felipe10trentini-oss/Controle-GLP.git`).
2. **Logo depois de cada alteração pronta:** `git add`, `git commit` e `git push` — sem esperar o fim do dia. O push já publica na Vercel.
3. Nunca enviar arquivos pelo "Add files via upload" do GitHub a partir de uma cópia antiga: baixe a versão atual antes, ou use o git.
4. Se o `git pull` der conflito, pare e pergunte ao usuário qual versão vale.