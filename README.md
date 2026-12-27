# Isométrica: perspectiva isométrica e vistas ortográficas

Aplicativo desenvolvido para os alunos da disciplina de Desenho Técnico do curso de Agronomia da Universidade Federal do Tocantins (UFT), Câmpus Universitário de Gurupi.
Professor responsável: Jacinto Pereira Santos.

Versão: 2.1 (novembro de 2026)

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `index.html` | O aplicativo: motor geométrico, interface, avaliação e relatórios |
| `exercicios.js` | A lista de peças. É o único arquivo que precisa ser editado para incluir ou alterar peças |
| `jspdf.umd.min.js` | Gerador de PDF (biblioteca jsPDF 2.5.1, licença MIT), incluído para funcionar sem internet |
| `jspdf-LICENSE.txt` | Licença da biblioteca jsPDF |
| `README.md` | Este guia |
| `CHANGELOG.md` | Histórico de versões |

Todos os arquivos ficam juntos na mesma pasta, sem subpastas, tanto no computador quanto no GitHub.

## Instalar o aplicativo (PC e celular)

- **PC (Chrome ou Edge):** abra o site e clique no ícone de instalar na barra de endereço, ou no botão **Instalar aplicativo** no rodapé.
- **Android (Chrome):** toque em **Instalar aplicativo** (aviso ou menu ⋮).
- **iPhone/iPad (Safari):** Compartilhar → **Adicionar à Tela de Início**.

Depois da primeira abertura, o aplicativo funciona sem internet. Quando há internet, baixa sozinho a versão nova publicada no GitHub.

## Publicar no GitHub Pages

1. No repositório `santosjp10.github.io`, abra a pasta `Perspectiva`.
2. Clique em Add file → Upload files, selecione todos os arquivos do pacote (`index.html`, `exercicios.js`, `jspdf.umd.min.js`, `jspdf-LICENSE.txt`, `README.md`, `CHANGELOG.md`) e confirme com Commit changes. Os arquivos antigos de mesmo nome são substituídos.
3. Aguarde alguns minutos e abra `https://santosjp10.github.io/Perspectiva/`. O rodapé mostra a versão em uso.

Sugestão: mantenha uma pasta de teste (por exemplo `Perspectiva-teste`) para conferir uma versão nova antes de substituir a dos alunos.

## Incluir uma peça

1. Abra o aplicativo e clique em **Painel do professor** (rodapé) → **Editor de peças**.
2. Monte a peça por camadas de blocos ou cole a definição em **Código (avançado)**. A pré-visualização mostra a perspectiva, as vistas e eventuais problemas.
3. Use **Testar no aplicativo** para desenhar a peça antes de publicá-la.
4. Clique em **Copiar código da peça** e cole a linha no fim da lista em `exercicios.js`, antes do `];` final.
5. Publique o `exercicios.js` e confira tudo em **Painel do professor** → **Verificar peças**.

Inclua peças novas sempre no fim da lista, para que os números das peças antigas não mudem.

## Senha do Painel do professor

1. Abra o Painel do professor → **Acesso**, informe login e senha e clique em **Gerar linha de acesso**.
2. Copie a linha gerada e, no arquivo `exercicios.js`, substitua a linha `window.ISO_PROFESSOR = null;` por ela.
3. Publique o `exercicios.js`. A partir daí, o painel pede login e senha; o acesso vale até o navegador ser fechado.

A senha não fica gravada no arquivo, apenas um código derivado dela. Para trocar a senha (ou se esquecê-la), gere uma linha nova e substitua a anterior.

## Links para a turma

| Link | Abre |
|---|---|
| `…/Perspectiva/` ou `#perspectiva` | Modo 1 (Vistas → Perspectiva), prática |
| `#vistas` | Modo 2 (Perspectiva → Vistas), prática |
| `#avaliacao` | Modo 1 em modo avaliação |
| `#avaliacao-vistas` | Modo 2 em modo avaliação |
| `…-lista-id1-id2-…` | Restringe a atividade às peças indicadas (gere pelo Painel do professor) |
| `#professor` | Abre o Painel do professor |

No modo avaliação, o gabarito fica desativado, as linhas faltantes não são destacadas e cada peça pode ser avaliada até 3 vezes por modo.

## Progresso dos alunos

O progresso fica no navegador de cada computador. Para trabalhar em mais de um computador e entregar o trabalho, o aluno usa **Salvar progresso**, que gera um arquivo `.json`. O professor abre esse arquivo com **Abrir progresso** e gera o relatório em PDF ou CSV. O código de verificação indica se o arquivo foi alterado manualmente.
