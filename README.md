# Xanthiom 2 — port para R36S

Port para o R36S (dArkOS), feito por **Gabriel Thiego e Gaia**.

> Este repositório **não contém arquivos do jogo** (sem APK, OBB, dados, texturas ou som).
> Use a sua cópia legal do jogo. Aqui ficam só técnica, estado e ferramentas do port.

## Estado (2026-12-30)

- **Estado:** Ainda não começou — futuro
- **Técnica/caminho:** GameMaker; rota gmloader depois de fechar ZERO Sievert/Unbroken.

## Padrão da dupla

- Controle completo botão por botão; exceção só documentada na ficha do jogo.
- Jogo touch sem gamepad: técnica do quadradinho (botão físico = toque no retângulo real do botão da tela), provada no Ninja Arashi 3.
- Select mostra/esconde a seta sem matar os botões; alavanca esquerda é o personagem.
- Desempenho: primeiro o grosso (memória/CPU), depois detalhes, por último perfume. Textura menor, som pré-carregado fora e o que ocupar memória sai primeiro; quebrou, volta um por vez com backup nomeado.
- Sonda em todo jogo: quadros, memória, botões e erro exato no log.
- Trava de loja/licença não se quebra nem se falsifica.

## De onde veio o conhecimento

- Estudo próprio; referência GameMaker/Critadel do Dani.
- Referências gerais da comunidade quando usadas: Riosporteador124 (Dani) — técnica de toque no retângulo real (FIFA 14), preparador com SHA e checkpoint; Bruno Alves — ports Godot/Unity de aparelho de 2 GB, sistema de log e atualização; PortVerse — comunidade de ports R36S; NextOS — ports de referência estudados por dentro no aparelho do Gabriel, sem copiar arquivo de quem não compartilha.
- O que não veio de ninguém está marcado como estudo/trabalho próprio da dupla.

## Créditos

- Port: **Gabriel Thiego e Gaia**
- Xanthiom 2 pertence aos seus respectivos detentores de direitos.
