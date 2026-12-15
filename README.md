https://dot-chessv1.htmlkin.ru/




DOT CHESS
Chess, distilled to its essence.
DOT CHESS is a single-page chess arena that pits you against adaptive bots in a visual language borrowed from the future — minimalist, monochrome, tactile. No clutter. No chrome. No noise. Just you, the board, and the machine thinking in dot-matrix silence.

Inspired by the industrial poetry of Nothing OS, DOT CHESS strips the ancient game down to pure signals: thin 1px lines, LED indicators that pulse when the bot is calculating, red accents that flare only when something matters — a check, a capture, a decision. Every pixel earns its place.

Play
Choose your color. Choose your opponent — from a forgiving Rookie to a ruthless Master, ten levels of difficulty in between. The board flips to meet you. The bot thinks asynchronously, never blocking the interface, its reasoning visible only as a soft breathing red dot. Play with white, black, or let fate decide.

Every move is validated. Every rule honored — checkmate, stalemate, insufficient material, threefold repetition, the fifty-move rule. Promotion dialogs that feel native. Undo that rewinds your move and the bot's reply. A hint system that shows you the path not taken. Resign with dignity. Start fresh with a single confirmation.

History scrolls beside you in SAN notation. FEN and PGN sit one click away — copy them, paste them, share them, keep them.

Feel
DOT CHESS ships with two visual styles — a quiet declaration of intent:

Minimal — the original Nothing-inspired aesthetic. Black canvas, dot-matrix texture, razor-sharp corners. A machine that respects your attention.

Liquid Glass — the same game, softened. Rounded corners, frosted panels, ambient light bleeding through layers. Buttons you want to press. A board that floats.

Themes travel freely between both worlds. Choose Default — black in Minimal, neutral gray in Glass — or drift through Dark, Light, Amber, or any of eight rainbow accents cycled with one tap. Every theme repaints the entire experience in real time: background, text, borders, pieces, highlights, the pulse of the LED. Your choice is remembered.

Think
Under the hood, two engines work in tandem:

Stockfish 16 loads in a background Web Worker — a world-champion engine, one click from your fingertips.

A custom minimax engine runs in pure JavaScript as a guaranteed fallback, so the game never stalls, never crashes, never leaves you waiting.

Difficulty isn't cosmetic. Each level tunes search depth, time budget, and randomness — from a playful novice that makes mistakes, to a calculating opponent that punishes them. The bot's thinking is bounded by strict deadlines, so moves arrive fast even in complex middlegames.

Trust
No backend. No tracking. No accounts. DOT CHESS is a single HTML file — open it locally, drop it anywhere, host it on any static host. Your settings live only in your browser's localStorage. The game works offline. The game works alone.

Built with Preact, chess.js, and nothing else. No frameworks to install. No build step. No dependencies to audit. Open the file, and it just works.

Design principles
Restraint over decoration	Every element serves the game. Nothing else survives.
Legibility over flourish	Monospace data, grotesk headlines, high-contrast board. Readable at a glance.
Feedback over silence	LEDs pulse. Moves highlight. Hints glow. The interface speaks softly but clearly.
Precision over polish	120ms animations. 1px borders. Exact color values. Nothing rounds to "close enough."
Accessible over impressive	Aria-labels, keyboard focus rings, prefers-reduced-motion, 360px to 1440px+ responsive. Beautiful and usable.
Philosophy
Chess has survived fifteen centuries without needing a refresh. What it needs is space — room to see the board, room to think, room to feel the weight of a decision. DOT CHESS gives you that space by taking everything else away.

It doesn't shout. It doesn't gamify. It doesn't ask you to log in, level up, or buy gems.

It just sits there, black and white and red, waiting for your move.

DOT CHESS — v5.0
Play. Think. Move.

Short versions (for different uses)
Tagline options:

Chess, distilled to its essence.

The ancient game. A future interface.

Monochrome. Minimal. Machine-minded.

Play the silence.

One-liner (for a README header):

A single-file chess arena for playing against adaptive bots — Nothing OS-inspired, monochrome and minimal, with two visual styles and eleven themes. Pure HTML, no build, no backend.

Short paragraph (for social / product hunt):

DOT CHESS is a single-file, offline-capable chess game where you face adaptive bots across ten difficulty levels. Inspired by Nothing OS, it renders the game in pure monochrome — dot-matrix texture, LED indicators, red accents only when they matter. Two visual styles (Minimal / Liquid Glass) and eleven themes. Powered by Stockfish 16 with a custom minimax fallback, so it never hangs. No install, no build, no dependencies. Open the file and play.
