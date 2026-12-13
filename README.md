# Academia Brumália — Criaturas & Feitiços

Jogo original em **pixel art** de escola de magia + captura de criaturas, inspirado pelos gêneros cozy life sim e monster-catching, com mundo, personagens, criaturas, nomes e arte próprios — nenhum asset, nome ou texto de outros jogos.

Um único arquivo `index.html` (HTML/CSS/JS puro, canvas 480×320 ampliado com `image-rendering: pixelated`, zero assets externos). Basta abrir no navegador ou publicar via GitHub Pages.

## O mundo (120×90 tiles)

- 🏰 **Centro:** Campus & Vila — Torre das Aulas, Café Bruma Doce, Dormitório, Empório da Coruja, Estufa Arcana, praça com fonte e quadro de missões
- 🌲 **Noroeste:** Floresta Sussurrante
- 🏔️ **Nordeste:** Montanha Gelada + Caverna de Cristal
- 🌊 **Sudoeste:** Lago Espelho (com ponte e juncos)
- 🏛️ **Sudeste:** Ruínas do Eclipse (lendárias moram aqui)

Câmera que segue o jogador, colisão por tiles, ciclo dia/noite com relógio e calendário, vagalumes à noite e criaturas de sombra mais frequentes no escuro.

## Criaturas canalizadoras (o coração do jogo)

- **24 espécies originais** em 8 elementos (fogo, água, planta, raio, gelo, sombra, luz, terra), raridades comum/raro/lendário, sprites pixel desenhados em código
- Encontros selvagens na grama alta, juncos, caverna e ruínas, com nível por zona
- **Batalha por turnos:** você é o mago e lança feitiços **canalizados pela criatura ativa** — mesmo elemento = **+50% de afinidade**, vantagem de tipo = +50% extra
- **Captura** com Cristais de Vínculo (chance maior com HP baixo e menor em lendárias)
- **Equipe de até 3** criaturas + coleção guardada; trocar de canalizadora em batalha, usar poção ou fugir
- XP, níveis e **evolução nos níveis 16 e 32** — nome e sprite mudam (3 formas por espécie)
- **Criaturéx** com vistas/capturadas, habitat e linha evolutiva

## Sistemas de vida na academia

- 🔮 **Aulas de runas** (mini-game de sequência, 8h–18h) desbloqueiam os **16 feitiços** (2 por elemento)
- 💜 6 NPCs que passeiam pelo mundo, diálogos, amizade diária e presentes favoritos
- 📜 Missões rotativas: capturar elemento, derrotar selvagens, entregar item
- ☕ Café e 🦉 Empório (comprar cristais, poções, comida), ⛲ fonte que cura a equipe, 🌿 estufa para colher itens, 🛏️ dormir avança o dia
- ⚡ Energia, 🪙 moedas, XP/nível de mago e **save automático** em `localStorage`

## Controles

- **WASD / Setas** — andar · **Shift** — correr · **E** — interagir
- **T** equipe · **P** Criaturéx · **I** bolsa · **Q** missões · **F** amigos · **Esc** fecha painel
- Celular: D-pad + botões A/≡ na tela

## Ideias de evolução

- Ginásios/desafios de mestres por elemento e torneio da academia
- Mais espécies, formas regionais e criatura lendária única por zona
- Interior dos prédios, estações do ano e eventos de calendário
- Troca de criaturas e batalha contra amigos via código de save
