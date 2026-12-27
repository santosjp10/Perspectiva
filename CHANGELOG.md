# Histórico de versões

## 2.4 (dezembro de 2026)
- Aplicativo instalável (PWA) no PC, Android e iPhone/iPad, com funcionamento sem internet depois da primeira abertura e atualização automática.
- Novos arquivos: `manifest.webmanifest`, `sw.js` e ícones. Ao publicar uma versão nova, altere o nome do CACHE em `sw.js`.

## 2.3.4 (dezembro de 2026)
- Prova em PDF: nas questões de vistas, a malha de resposta fica só quadriculada, sem os quadros e os nomes das vistas (no gabarito os nomes continuam, para orientar a correção).

## 2.3.3 (dezembro de 2026)
- Prova em PDF: retirada a marcação do ponto inicial na perspectiva e nas vistas; enunciados e instruções ajustados.

## 2.3.2 (dezembro de 2026)
- Lista de peças também embutida no `index.html`: se o `exercicios.js` faltar ou tiver erro, o aplicativo abre com a lista interna e mostra um aviso, em vez de parar.

## 2.3.1 (dezembro de 2026)
- Prova em PDF: opção de 1, 2 ou 3 questões por folha.

## 2.3 (dezembro de 2026)
- Painel do professor, aba "Prova em PDF": monta avaliação impressa com as vistas ou a perspectiva de cada peça e a malha de resposta com o ponto inicial; gabarito em arquivo separado; versões A a D com ordem embaralhada.

## 2.2 (novembro de 2026)
- Login e senha para o Painel do professor, configurados pelo próprio painel (seção Acesso) e gravados como código derivado da senha no `exercicios.js`.

## 2.1.1 (novembro de 2026)
- Gerador de PDF movido para a mesma pasta do aplicativo (sem a subpasta `vendor`), para facilitar o envio ao GitHub pelo navegador.

## 2.1 (novembro de 2026)
- Lista de peças separada no arquivo `exercicios.js`, com verificação de cada peça ao abrir: peças com erro de cadastro são ignoradas e listadas, sem impedir o funcionamento do aplicativo.
- Painel do professor (rodapé ou `#professor`): gerador de link de atividade (modo, avaliação e lista de peças), editor de peças com pré-visualização e verificação de todas as peças.
- Atividades com lista de peças: a nota geral e os relatórios consideram só as peças da atividade.
- Nota: o conceito "Excelente" (95 a 100) passa a exigir desenho sem erros; desenhos com algum erro ficam limitados a 94.
- Zoom e deslocamento da malha: botões + e −, Ajustar, ferramenta Mover, Ctrl + roda do mouse e gesto de pinça com dois dedos.
- Modo 2: botão Ampliar para ver a perspectiva em tamanho grande.
- Gerador de PDF incluído no pacote (funciona sem internet).
- Número da versão no rodapé, no relatório em PDF, no CSV e no arquivo de progresso.

## 2.0 (novembro de 2026)
- Arquivo de progresso (salvar e abrir) com código de verificação.
- Registro da nota da 1ª tentativa e da consulta ao gabarito; modo avaliação por link.
- Malha nas faces da perspectiva no modo 2.
- Modo 2: Perspectiva → Vistas, com seleção automática das peças dedutíveis e vista de trás.

## 1.x (outubro de 2026)
- Modo 1: Vistas → Perspectiva, com avaliação automática, progresso por aluno e relatórios em PDF e CSV.
