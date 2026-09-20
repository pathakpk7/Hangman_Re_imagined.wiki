<html>
<body>
<!--StartFragment--><html><head></head><body><p>Below is a <strong>complete, single copy-paste Wiki Home page</strong> for the repository. It is written as a GitHub Wiki page rather than a README, so it focuses on <strong>what the project is, how the systems work, architecture, mechanics, progression, data sources, development, and roadmap</strong>.</p><pre><code class="language-markdown"># Hangman Reimagined

&gt; A modern, vocabulary-driven interpretation of the classic Hangman game.

---

## Table of Contents

- [About](#about)
- [Project Vision](#project-vision)
- [Core Gameplay](#core-gameplay)
- [Game Modes](#game-modes)
- [Classic Mode](#classic-mode)
- [Classic Level Progression](#classic-level-progression)
- [Vocabulary Difficulty System](#vocabulary-difficulty-system)
- [Word DNA](#word-dna)
- [Word Lifeline](#word-lifeline)
- [Heart System](#heart-system)
- [Hint System](#hint-system)
- [Categories](#categories)
- [Player Progression](#player-progression)
- [Statistics](#statistics)
- [Vocabulary Data Sources](#vocabulary-data-sources)
- [Vocabulary Processing Pipeline](#vocabulary-processing-pipeline)
- [Game Architecture](#game-architecture)
- [Frontend](#frontend)
- [Backend](#backend)
- [Database](#database)
- [Authentication](#authentication)
- [Game State](#game-state)
- [API Architecture](#api-architecture)
- [Repository Architecture](#repository-architecture)
- [Security](#security)
- [UI and Design Philosophy](#ui-and-design-philosophy)
- [Project Structure](#project-structure)
- [Development Setup](#development-setup)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [Testing](#testing)
- [Development Roadmap](#development-roadmap)
- [Future Possibilities](#future-possibilities)
- [Contributing](#contributing)
- [License](#license)

---

# About

**Hangman Reimagined** is a full-stack vocabulary game inspired by the traditional Hangman word-guessing game.

The project keeps the fundamental simplicity of Hangman while introducing a deeper vocabulary system, structured progression, strategic assistance, multiple gameplay modes, player accounts, persistent statistics, and learning-oriented mechanics.

The player is not simply presented with random words.

Instead, the game gradually introduces increasingly difficult vocabulary and uses information such as word frequency, length, spelling complexity, semantic information, category, and rarity to determine the appropriate difficulty.

The result is intended to feel less like a basic Hangman clone and more like an **interactive vocabulary-learning game**.

---

# Project Vision

The central idea behind the project is:

&gt; **Guess the word. Learn the word. Master the vocabulary.**

Traditional Hangman focuses primarily on whether the player can guess the hidden word.

Hangman Reimagined expands that experience into:

```text
Guessing
   +
Vocabulary
   +
Learning
   +
Progression
   +
Strategy
   +
Competition With Yourself</code></pre><p>The player should gradually move from familiar everyday words toward uncommon, academic, specialized, and expert-level vocabulary.</p><hr><h1>Core Gameplay</h1><p>The fundamental game loop remains intentionally simple.</p><pre><code class="language-text">Start Game
     ↓
Select Word
     ↓
Display Hidden Word
     ↓
Guess Letter
     ↓
 ┌───────────────┐
 │ Correct Guess │
 └───────┬───────┘
         ↓
   Reveal Letter
         ↓
     Continue</code></pre><p>For an incorrect guess:</p><pre><code class="language-text">Guess Letter
     ↓
Incorrect
     ↓
Lose 1 Heart
     ↓
Continue</code></pre><p>The player wins when all letters in the target word have been revealed.</p><p>The player loses when all available hearts are exhausted.</p><hr><h1>Game Rules</h1><h2>Correct Guess</h2><p>When the player selects a letter that exists in the target word:</p><ul><li><p>All applicable occurrences are revealed according to the game's reveal rules.</p></li><li><p>No heart is lost.</p></li><li><p>The game continues.</p></li><li><p>Correct-guess scoring is applied.</p></li><li><p>Combo/progression mechanics can continue.</p></li></ul><h2>Incorrect Guess</h2><p>When the player selects a letter that does not exist in the target word:</p><ul><li><p>One heart is removed.</p></li><li><p>The letter is marked as incorrect.</p></li><li><p>The game state is updated.</p></li><li><p>The player can continue if hearts remain.</p></li></ul><h2>Repeated Guess</h2><p>A letter that has already been guessed should not:</p><ul><li><p>Remove another heart.</p></li><li><p>Count as a new valid guess.</p></li><li><p>Manipulate the score.</p></li><li><p>Trigger duplicate rewards.</p></li></ul><p>The UI should clearly indicate that the letter has already been attempted.</p><h2>Win</h2><p>A game is completed successfully when every required letter position has been revealed.</p><h2>Loss</h2><p>A game is lost when the player has no hearts remaining before completing the word.</p><hr><h1>Game Modes</h1><p>Hangman Reimagined contains multiple gameplay modes designed for different purposes.</p><hr><h2>Classic Mode</h2><p>Classic Mode is the primary progression experience.</p><p>It contains:</p><p><strong>100 levels</strong></p><p>The vocabulary becomes progressively more difficult as the player advances.</p><blockquote><p>100 levels. One vocabulary journey.</p></blockquote><p>Classic Mode is designed around controlled vocabulary progression rather than unrestricted random word selection.</p><hr><h2>Daily Challenge</h2><p>Daily Challenge provides a new vocabulary challenge each day.</p><p>The difficulty can vary from day to day.</p><p>The player does not know in advance whether the daily word will be easy, moderate, or extremely difficult.</p><blockquote><p>One word. One challenge. Every day.</p></blockquote><p>Daily Challenge can provide special rewards such as:</p><ul><li><p>XP</p></li><li><p>Hearts</p></li><li><p>Word Lifelines</p></li><li><p>Streak progress</p></li><li><p>Achievements</p></li></ul><hr><h2>Practice Mode</h2><p>Practice Mode is designed specifically for learning and experimentation.</p><p>Practice Mode:</p><ul><li><p>Does not consume hearts.</p></li><li><p>Does not negatively affect progression.</p></li><li><p>Allows players to experiment with unfamiliar words.</p></li><li><p>Can be used to understand vocabulary and game mechanics.</p></li></ul><blockquote><p>Learn without risking your hearts.</p></blockquote><p>Practice statistics remain separate from competitive/progression-oriented statistics.</p><hr><h2>Timed Mode</h2><p>Timed Mode introduces time pressure.</p><p>The player must solve vocabulary questions as quickly as possible.</p><p>The mode is designed to test:</p><ul><li><p>Vocabulary recognition</p></li><li><p>Reaction speed</p></li><li><p>Letter recognition</p></li><li><p>Decision-making under pressure</p></li></ul><blockquote><p>Think fast. Guess faster.</p></blockquote><p>Timed Mode maintains separate statistics from Classic Mode.</p><hr><h2>Infinite Mode</h2><p>Infinite Mode removes the fixed 100-level structure.</p><p>Players continue solving words until:</p><ul><li><p>They fail.</p></li><li><p>They choose to stop.</p></li><li><p>The session otherwise ends.</p></li></ul><p>Infinite Mode maintains its own statistics and records.</p><blockquote><p>Keep playing until you decide to stop.</p></blockquote><hr><h1>Classic Mode</h1><p>Classic Mode is the structured vocabulary journey of Hangman Reimagined.</p><p>The game contains exactly:</p><p><strong>100 levels</strong></p><p>Each level has an associated difficulty range.</p><p>The objective is to make the progression feel gradual.</p><p>A player should not move from a very easy Level 4 word directly into an extremely obscure Level 5 word.</p><p>Instead:</p><pre><code class="language-text">Level 1
   ↓
Level 2
   ↓
Level 3
   ↓
Level 4
   ↓
Level 5
   ↓
...
   ↓
Level 50
   ↓
...
   ↓
Level 100</code></pre><p>Difficulty should increase progressively throughout the journey.</p><hr><h1>Classic Level Progression</h1><p>The initial difficulty structure is:</p>
Levels | Difficulty | General Characteristics
-- | -- | --
1–4 | Very Easy | Short, extremely common words
5–9 | Easy | Common vocabulary with slightly more variation
10–19 | Easy / Intermediate | Familiar but less obvious words
20–29 | Intermediate | Broader vocabulary and moderate spelling complexity
30–39 | Challenging | More unusual spelling and vocabulary
40–49 | Challenging+ | Longer and less common words
50–59 | Hard | Uncommon vocabulary and complex patterns
60–69 | Hard+ | Longer, less familiar vocabulary
70–79 | Advanced | Academic and professional vocabulary
80–89 | Expert | Rare and specialized vocabulary
90–99 | Very Expert | Obscure and highly challenging vocabulary
100 | Hardcore Expert | Maximum intended difficulty

<p>These ranges are configurable and can evolve as the vocabulary dataset is refined.</p><hr><h1>Difficulty Is Not Just Word Length</h1><p>A major design principle is that word length alone should never determine difficulty.</p><p>For example:</p><pre><code class="language-text">INFORMATION</code></pre><p>may be long but very familiar.</p><p>Meanwhile:</p><pre><code class="language-text">QUIZZED</code></pre><p>is shorter but can be considerably more difficult because of its spelling pattern.</p><p>Therefore:</p><pre><code class="language-text">Difficulty Score =
    Length
  + Frequency
  + Spelling Complexity
  + Letter Patterns
  + Rarity
  + Semantic Familiarity
  + Category
  + Other Vocabulary Features</code></pre><p>This allows the game to create a more realistic difficulty curve.</p><hr><h1>Level-Aware Word Selection</h1><p>Classic Mode must never simply select a random word from the entire vocabulary database.</p><p>Incorrect approach:</p><pre><code class="language-text">randomWord(allWords)</code></pre><p>Instead, the game uses the current level.</p><p>Conceptually:</p><pre><code class="language-text">getWordForClassicLevel(level)</code></pre><p>The selection process is:</p><pre><code class="language-text">Current Level
      ↓
Load Level Configuration
      ↓
Filter Eligible Vocabulary
      ↓
Calculate / Verify Difficulty
      ↓
Remove Recently Used Words
      ↓
Select Candidate
      ↓
Validate
      ↓
Return Word</code></pre><p>This ensures that beginner levels remain accessible while advanced levels can contain challenging vocabulary.</p><hr><h1>Progressive Difficulty</h1><p>Adjacent levels should have overlapping difficulty ranges.</p><p>For example:</p><pre><code class="language-text">Level 9
   ↓
Easy / Intermediate
   ↓
Level 10
   ↓
Easy / Intermediate
   ↓
Level 11
   ↓
Intermediate</code></pre><p>The game should avoid sudden difficulty spikes.</p><p>Likewise:</p><pre><code class="language-text">Level 49
   ↓
Challenging+
   ↓
Level 50
   ↓
Hard</code></pre><p>should still feel like a natural progression.</p><hr><h1>Long Word Progression</h1><p>Long words should primarily appear in later Classic levels.</p><p>Early levels should prioritize:</p><ul><li><p>Short words</p></li><li><p>Familiar words</p></li><li><p>Common words</p></li><li><p>Straightforward spelling</p></li></ul><p>Later levels can progressively introduce:</p><ul><li><p>Longer words</p></li><li><p>Rare words</p></li><li><p>Complex spelling</p></li><li><p>Specialized terminology</p></li><li><p>Academic vocabulary</p></li><li><p>Professional vocabulary</p></li></ul><p>This prevents beginners from encountering extremely long or obscure words before they have developed sufficient vocabulary progression.</p><hr><h1>Word DNA</h1><p>Every word can have a collection of measurable properties referred to as its <strong>Word DNA</strong>.</p><p>Example:</p><pre><code class="language-text">Word:
ASTRONAUT</code></pre><p>Possible Word DNA:</p><pre><code class="language-text">Length: 8
Vowels: 4
Consonants: 4
Repeated Letters: 0
Frequency: Common
Category: Space
Part of Speech: Noun
Difficulty: Moderate</code></pre><p>Word DNA can be used for:</p><ul><li><p>Difficulty calculation</p></li><li><p>Word selection</p></li><li><p>Hints</p></li><li><p>Statistics</p></li><li><p>Learning cards</p></li><li><p>Future game mechanics</p></li><li><p>Adaptive difficulty</p></li></ul><p>The purpose is to make the vocabulary engine understand the structure of a word instead of treating every word as an identical string.</p><hr><h1>Word Lifeline</h1><p>The <strong>Word Lifeline</strong> is a strategic assistance feature.</p><p>It becomes available when the player reaches:</p><p><strong>Classic Level 5</strong></p><p>The player can choose between two types of assistance.</p><hr><h2>Reveal a Letter</h2><p>The player can reveal one unrevealed letter from the target word.</p><p>Example:</p><pre><code class="language-text">Before:

_ _ _ _ _ _ _ _

After:

_ _ T _ _ _ _ _</code></pre><p>The revealed letter does not automatically solve the word.</p><p>The player must continue playing.</p><hr><h2>Striking Clue</h2><p>The player receives a strong one-sentence clue about the target word.</p><p>The clue should provide meaningful semantic information without directly revealing the answer.</p><p>Example:</p><pre><code class="language-text">Target:

ASTRONAUT</code></pre><p>Clue:</p><blockquote><p>This is the person who leaves Earth to work beyond its atmosphere.</p></blockquote><p>The player still needs to identify the word.</p><hr><h1>Word Lifeline Rules</h1><p>The Word Lifeline:</p><ul><li><p>Is locked before Classic Level 5.</p></li><li><p>Becomes available at Level 5.</p></li><li><p>Has a limited inventory.</p></li><li><p>Can be earned through progression and selected rewards.</p></li><li><p>Does not automatically complete the word.</p></li><li><p>Must be validated by the backend.</p></li><li><p>Must persist across sessions.</p></li></ul><p>Possible sources of additional Lifelines include:</p><ul><li><p>Classic milestones</p></li><li><p>Daily Challenge rewards</p></li><li><p>Achievements</p></li><li><p>Streak rewards</p></li><li><p>Special events</p></li></ul><p>Unlimited farming should be avoided.</p><hr><h1>Heart System</h1><p>Classic Mode uses a five-heart system.</p><pre><code class="language-text">Maximum Hearts = 5</code></pre><h3>Incorrect Guess</h3><pre><code class="language-text">Incorrect Guess
      ↓
-1 Heart</code></pre><h3>Correct Guess</h3><pre><code class="language-text">Correct Guess
      ↓
No Heart Loss</code></pre><h3>Regeneration</h3><pre><code class="language-text">1 Heart / 2 Minutes</code></pre><p>A completely empty five-heart system therefore requires:</p><pre><code class="language-text">10 Minutes</code></pre><p>for a full refill.</p><p>The maximum heart capacity remains:</p><pre><code class="language-text">5</code></pre><p>Additional game modes can provide ways to earn hearts without bypassing the normal regeneration system indefinitely.</p><hr><h1>Hint System</h1><p>Hints and Word Lifelines are separate systems.</p><p>A normal hint can provide lightweight information about the word.</p><p>The Word Lifeline is a stronger strategic mechanic that allows the player to choose between:</p><pre><code class="language-text">Reveal a Letter</code></pre><p>or:</p><pre><code class="language-text">Striking Clue</code></pre><p>This distinction keeps the game's assistance system understandable.</p><hr><h1>Five Consecutive Losses</h1><p>The game can track consecutive losses.</p><p>After five consecutive losses, the player receives a short witty message encouraging vocabulary improvement.</p><p>The message should:</p><ul><li><p>Be playful.</p></li><li><p>Avoid being insulting.</p></li><li><p>Encourage continued learning.</p></li><li><p>Fit the game's editorial personality.</p></li></ul><p>The feature should not become repetitive or annoying.</p><hr><h1>Categories</h1><p>Words can be organized into multiple categories.</p><h2>Core Categories</h2><ul><li><p>Technology</p></li><li><p>Science</p></li><li><p>Nature</p></li><li><p>Animals</p></li><li><p>Space</p></li><li><p>Geography</p></li><li><p>Food &amp; Cooking</p></li><li><p>Sports</p></li><li><p>History</p></li><li><p>Medicine</p></li><li><p>Arts &amp; Culture</p></li><li><p>Psychology</p></li><li><p>Engineering</p></li></ul><h2>Specialized Categories</h2><ul><li><p>Computing</p></li><li><p>AI &amp; Future</p></li><li><p>Architecture</p></li><li><p>Literature</p></li><li><p>Music</p></li><li><p>Environment</p></li><li><p>Ocean</p></li><li><p>Weather</p></li><li><p>Mythology</p></li></ul><h2>Vocabulary Categories</h2><ul><li><p>Common English</p></li><li><p>Uncommon English</p></li><li><p>Rare English</p></li><li><p>Academic</p></li><li><p>Professional</p></li><li><p>Obscure</p></li></ul><h2>Fun Categories</h2><ul><li><p>Mystery</p></li><li><p>Adventure</p></li><li><p>Fantasy</p></li><li><p>Horror</p></li><li><p>Beautiful Words</p></li><li><p>Tricky Spelling</p></li><li><p>Monster Words</p></li></ul><p>The category system should remain extensible.</p><hr><h1>Player Progression</h1><p>The game maintains persistent player progression.</p><p>Potential progression properties include:</p><pre><code class="language-text">Classic Level
XP
Hearts
Word Lifelines
Achievements
Streaks
Games Played
Games Won
Words Solved
Mode Statistics</code></pre><p>Progression should be stored persistently for authenticated users.</p><hr><h1>Statistics</h1><p>Statistics are tracked separately by game mode where appropriate.</p><p>Potential statistics include:</p><ul><li><p>Games played</p></li><li><p>Games won</p></li><li><p>Games lost</p></li><li><p>Win rate</p></li><li><p>Words solved</p></li><li><p>Average guesses</p></li><li><p>Average solve time</p></li><li><p>Longest streak</p></li><li><p>Highest Classic level</p></li><li><p>XP earned</p></li><li><p>Daily Challenge results</p></li><li><p>Timed Mode performance</p></li><li><p>Infinite Mode records</p></li></ul><p>Practice Mode statistics should not negatively affect progression-oriented statistics.</p><hr><h1>Vocabulary Data Sources</h1><p>The vocabulary system is built around freely available/open language resources.</p><hr><h2>dwyl/english-words</h2><p>Used as the primary broad English vocabulary corpus.</p><p>It provides a large collection of English words that can be processed and filtered for game usage.</p><hr><h2>wordfreq</h2><p>Used for word-frequency information.</p><p>Frequency can help distinguish:</p><pre><code class="language-text">Very Common
      ↓
Common
      ↓
Uncommon
      ↓
Rare
      ↓
Very Rare</code></pre><p>This information contributes to difficulty scoring.</p><hr><h2>WordNet</h2><p>WordNet provides semantic information including:</p><ul><li><p>Definitions</p></li><li><p>Synonyms</p></li><li><p>Word relationships</p></li><li><p>Parts of speech</p></li><li><p>Semantic groupings</p></li></ul><p>WordNet can help generate richer vocabulary experiences and contextual clues.</p><hr><h1>Vocabulary Processing Pipeline</h1><p>The vocabulary pipeline can be represented as:</p><pre><code class="language-text">Raw Word Corpus
       ↓
Data Cleaning
       ↓
Duplicate Removal
       ↓
Invalid Word Filtering
       ↓
Frequency Analysis
       ↓
WordNet Enrichment
       ↓
Part-of-Speech Detection
       ↓
Category Assignment
       ↓
Word DNA Generation
       ↓
Difficulty Calculation
       ↓
Level Assignment
       ↓
Database / Game Vocabulary Pool</code></pre><hr><h1>Vocabulary Filtering</h1><p>Not every word from a large English corpus should automatically appear in the game.</p><p>Potential filters include:</p><ul><li><p>Extremely obscure tokens</p></li><li><p>Invalid dictionary entries</p></li><li><p>Non-English entries</p></li><li><p>Technical noise</p></li><li><p>Abbreviations where inappropriate</p></li><li><p>Unplayable strings</p></li><li><p>Offensive or unsuitable entries where required</p></li><li><p>Words without sufficient semantic information for relevant game modes</p></li></ul><p>The final filtering policy should be configurable.</p><hr><h1>Word Difficulty Model</h1><p>A conceptual difficulty model may use:</p><pre><code class="language-text">Difficulty Score
│
├── Word Length
├── Frequency
├── Letter Frequency
├── Repeated Letters
├── Rare Letters
├── Consonant Clusters
├── Vowel Patterns
├── Spelling Complexity
├── Semantic Familiarity
├── Category
└── Rarity</code></pre><p>The exact mathematical weighting can be tuned through testing.</p><hr><h1>Game Architecture</h1><p>The project follows a layered architecture.</p><pre><code class="language-text">┌───────────────────────────────┐
│          Flutter UI           │
├───────────────────────────────┤
│       Riverpod State          │
├───────────────────────────────┤
│        Game Services          │
├───────────────────────────────┤
│       Repository Layer        │
├───────────────────────────────┤
│         FastAPI API           │
├───────────────────────────────┤
│       Service Layer           │
├───────────────────────────────┤
│        SQLAlchemy             │
├───────────────────────────────┤
│         PostgreSQL            │
└───────────────────────────────┘</code></pre><p>The separation allows individual components to evolve without tightly coupling the entire application.</p><hr><h1>Frontend</h1><p>The frontend is built using:</p><ul><li><p>Flutter</p></li><li><p>Dart</p></li><li><p>Material 3</p></li><li><p>Riverpod</p></li><li><p>GoRouter</p></li><li><p>Flutter Animate</p></li><li><p>Google Fonts</p></li><li><p>Dio</p></li><li><p>SharedPreferences</p></li></ul><p>The frontend is responsible for:</p><ul><li><p>UI</p></li><li><p>Navigation</p></li><li><p>Local state</p></li><li><p>User interactions</p></li><li><p>Animations</p></li><li><p>Game presentation</p></li><li><p>API communication</p></li></ul><p>Important game validation should not rely solely on frontend logic.</p><hr><h1>Backend</h1><p>The backend is built using:</p><ul><li><p>Python</p></li><li><p>FastAPI</p></li><li><p>Pydantic</p></li><li><p>SQLAlchemy</p></li></ul><p>The backend is responsible for:</p><ul><li><p>Authentication-related operations</p></li><li><p>Game sessions</p></li><li><p>Word selection</p></li><li><p>Game-state validation</p></li><li><p>Progression</p></li><li><p>Rewards</p></li><li><p>Statistics</p></li><li><p>Lifeline validation</p></li><li><p>Database operations</p></li></ul><hr><h1>Database</h1><p>The project uses:</p><p><strong>PostgreSQL</strong></p><p>with:</p><p><strong>Supabase</strong></p><p>as the current infrastructure provider.</p><p>The application should avoid tightly coupling core business logic to Supabase-specific database behavior.</p><p>Instead:</p><pre><code class="language-text">Game Logic
     ↓
Service Layer
     ↓
Repository Interface
     ↓
PostgreSQL Implementation</code></pre><p>This allows the database provider to change later.</p><p>For example:</p><pre><code class="language-text">Supabase PostgreSQL</code></pre><p>can later be replaced with:</p><pre><code class="language-text">Neon PostgreSQL</code></pre><p>with minimal changes to the rest of the application.</p><hr><h1>Authentication</h1><p>Authenticated users can maintain persistent game progress.</p><p>User-related data can include:</p><pre><code class="language-text">User
 ├── Profile
 ├── Classic Progress
 ├── XP
 ├── Hearts
 ├── Word Lifelines
 ├── Achievements
 ├── Statistics
 └── Game History</code></pre><p>Authentication should be handled separately from gameplay logic.</p><hr><h1>Game State</h1><p>A typical active game state may contain:</p><pre><code class="language-text">Game ID
Mode
Level
Target Word
Revealed Positions
Guessed Letters
Correct Letters
Incorrect Letters
Remaining Hearts
Score
Combo
Lifelines Used
Start Time
Game Status</code></pre><p>The server should validate critical state transitions.</p><hr><h1>Game State Lifecycle</h1><pre><code class="language-text">Game Created
     ↓
Word Selected
     ↓
Game Started
     ↓
Player Guesses
     ↓
State Updated
     ↓
 ┌───────────────┐
 │ Word Complete │
 └───────┬───────┘
         ↓
        WIN

OR

 ┌────────────────┐
 │ Hearts = 0     │
 └───────┬────────┘
         ↓
       LOSS</code></pre><hr><h1>API Architecture</h1><p>The API should be organized around domain responsibilities.</p><p>Possible API areas:</p><pre><code class="language-text">/auth
/users
/game
/classic
/daily
/practice
/timed
/infinite
/words
/lifelines
/statistics
/achievements</code></pre><p>The exact endpoint structure can evolve with implementation.</p><hr><h1>Repository Architecture</h1><p>Database access should be isolated behind repositories.</p><p>Conceptually:</p><pre><code class="language-text">GameService
     ↓
GameRepository
     ↓
PostgreSQL</code></pre><p>and:</p><pre><code class="language-text">UserService
     ↓
UserRepository
     ↓
PostgreSQL</code></pre><p>This prevents game logic from directly depending on SQL queries or a specific database provider.</p><hr><h1>Security</h1><p>Important gameplay values must not be trusted from the client.</p><p>The backend should validate:</p><ul><li><p>Current level</p></li><li><p>Heart count</p></li><li><p>Lifeline inventory</p></li><li><p>Game ownership</p></li><li><p>Active game</p></li><li><p>Target word</p></li><li><p>Rewards</p></li><li><p>XP</p></li><li><p>Game completion</p></li><li><p>Statistics</p></li></ul><p>The client should never be able to simply submit:</p><pre><code class="language-text">hearts = 5
xp = 100000
level = 100
lifelines = 999</code></pre><p>and have the server accept those values.</p><hr><h1>Word Lifeline Validation</h1><p>When a player requests a Lifeline, the server should verify:</p><pre><code class="language-text">Is user authenticated?
        ↓
Is Lifeline unlocked?
        ↓
Does user have a Lifeline available?
        ↓
Is there an active game?
        ↓
Has a Lifeline already been used for this game?
        ↓
Is requested Lifeline type valid?
        ↓
Apply Lifeline
        ↓
Update inventory
        ↓
Return result</code></pre><p>This prevents client-side manipulation.</p><hr><h1>UI and Design Philosophy</h1><p>The project follows a <strong>Living Dictionary</strong> visual direction.</p><p>The interface is intended to combine:</p><ul><li><p>Interactive dictionary aesthetics</p></li><li><p>Editorial layouts</p></li><li><p>Modern word games</p></li><li><p>Typography-focused design</p></li><li><p>Minimal visual noise</p></li></ul><p>The game should not resemble a generic SaaS dashboard.</p><hr><h1>UI Principles</h1><p>The interface should avoid:</p><ul><li><p>Generic blue/purple dashboard styling</p></li><li><p>Giant cards</p></li><li><p>Excessive rounded containers</p></li><li><p>Excessive gradients</p></li><li><p>Unnecessary glassmorphism</p></li><li><p>Oversized icons</p></li><li><p>Emoji-based UI</p></li><li><p>Cluttered statistics dashboards</p></li></ul><p>The interface should emphasize:</p><ul><li><p>Typography</p></li><li><p>Compact controls</p></li><li><p>Strong hierarchy</p></li><li><p>Editorial spacing</p></li><li><p>Subtle borders</p></li><li><p>Restrained animations</p></li><li><p>Clear feedback</p></li><li><p>Responsive layouts</p></li></ul><hr><h1>No Emoji UI Rule</h1><p>The application intentionally uses:</p><p><strong>No emojis anywhere in the UI.</strong></p><p>This includes:</p><ul><li><p>Navigation</p></li><li><p>Buttons</p></li><li><p>Game feedback</p></li><li><p>Cards</p></li><li><p>Statistics</p></li><li><p>Profile</p></li><li><p>Empty states</p></li><li><p>Notifications</p></li><li><p>Hints</p></li><li><p>Lifelines</p></li><li><p>Achievements</p></li></ul><p>Use:</p><ul><li><p>Vector icons</p></li><li><p>SVG illustrations</p></li><li><p>Material Icons</p></li><li><p>Custom graphics</p></li><li><p>Typography</p></li><li><p>Shapes</p></li><li><p>Animation</p></li></ul><p>instead.</p><hr><h1>Project Structure</h1><p>A conceptual project structure:</p><pre><code class="language-text">hangman-reimagined/
│
├── frontend/
│   ├── lib/
│   │   ├── core/
│   │   ├── features/
│   │   │   ├── auth/
│   │   │   ├── game/
│   │   │   ├── classic/
│   │   │   ├── daily/
│   │   │   ├── practice/
│   │   │   ├── timed/
│   │   │   ├── infinite/
│   │   │   ├── profile/
│   │   │   └── statistics/
│   │   │
│   │   ├── services/
│   │   ├── repositories/
│   │   └── main.dart
│   │
│   └── pubspec.yaml
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── game/
│   │   └── main.py
│   │
│   └── requirements.txt
│
├── data/
│   ├── words/
│   └── processing/
│
├── docs/
│
├── tests/
│
└── README.md</code></pre><p>The actual implementation may vary.</p><hr><h1>Development Setup</h1><h2>Prerequisites</h2><p>Install:</p><ul><li><p>Flutter SDK</p></li><li><p>Dart</p></li><li><p>Python</p></li><li><p>Git</p></li><li><p>PostgreSQL/Supabase access</p></li></ul><p>Verify Flutter:</p><pre><code class="language-bash">flutter doctor</code></pre><p>Verify Dart:</p><pre><code class="language-bash">dart --version</code></pre><p>Verify Python:</p><pre><code class="language-bash">python --version</code></pre><p>Verify Git:</p><pre><code class="language-bash">git --version</code></pre><hr><h1>Frontend Setup</h1><p>Navigate to the frontend:</p><pre><code class="language-bash">cd frontend</code></pre><p>Install dependencies:</p><pre><code class="language-bash">flutter pub get</code></pre><p>Run the application:</p><pre><code class="language-bash">flutter run</code></pre><p>For web:</p><pre><code class="language-bash">flutter run -d chrome</code></pre><hr><h1>Backend Setup</h1><p>Navigate to the backend:</p><pre><code class="language-bash">cd backend</code></pre><p>Create a virtual environment:</p><pre><code class="language-bash">python -m venv venv</code></pre><p>Activate it on Windows:</p><pre><code class="language-bash">venv\Scripts\activate</code></pre><p>Install dependencies:</p><pre><code class="language-bash">pip install -r requirements.txt</code></pre><p>Run FastAPI:</p><pre><code class="language-bash">uvicorn app.main:app --reload</code></pre><p>The development API should then be available through the configured local backend address.</p><hr><h1>Environment Variables</h1><p>Secrets must never be committed to the repository.</p><p>Example environment configuration:</p><pre><code class="language-env">DATABASE_URL=
SUPABASE_URL=
SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
JWT_SECRET=</code></pre><p>Use a local <code inline="">.env</code> file during development.</p><p>Make sure <code inline="">.env</code> is included in <code inline="">.gitignore</code>.</p><hr><h1>Testing</h1><p>Testing should cover both gameplay and infrastructure.</p><h2>Gameplay Tests</h2><ul><li><p>Correct letter guessing</p></li><li><p>Incorrect letter guessing</p></li><li><p>Repeated letter guessing</p></li><li><p>Word completion</p></li><li><p>Game loss</p></li><li><p>Heart deduction</p></li><li><p>Heart regeneration</p></li><li><p>Score calculation</p></li><li><p>Combo behavior</p></li><li><p>Lifeline usage</p></li></ul><h2>Vocabulary Tests</h2><ul><li><p>Word filtering</p></li><li><p>Frequency scoring</p></li><li><p>Difficulty calculation</p></li><li><p>Level assignment</p></li><li><p>Category assignment</p></li><li><p>Word DNA generation</p></li><li><p>Duplicate prevention</p></li></ul><h2>Progression Tests</h2><ul><li><p>Level completion</p></li><li><p>Level unlocking</p></li><li><p>Classic progression</p></li><li><p>Level 5 Lifeline unlock</p></li><li><p>XP calculation</p></li><li><p>Reward handling</p></li></ul><h2>Backend Tests</h2><ul><li><p>Authentication</p></li><li><p>Authorization</p></li><li><p>API validation</p></li><li><p>Database operations</p></li><li><p>Game-state validation</p></li><li><p>Lifeline validation</p></li><li><p>Statistics persistence</p></li></ul><hr><h1>Important Classic Mode Test Levels</h1><p>The following levels should receive dedicated testing:</p><pre><code class="language-text">Level 1
Level 5
Level 10
Level 25
Level 50
Level 75
Level 90
Level 100</code></pre><p>The purpose is to verify that vocabulary difficulty increases appropriately throughout the progression.</p><hr><h1>Development Roadmap</h1><h2>Phase 1 — Core Gameplay</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Basic Hangman concept</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Reliable game-state management</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Correct letter handling</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Incorrect letter handling</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Heart system</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Game completion</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Game-over handling</p></li></ul><hr><h2>Phase 2 — Vocabulary Engine</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> English word corpus integration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Data cleaning</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Word filtering</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Frequency analysis</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> WordNet enrichment</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Word DNA</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Difficulty scoring</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Category classification</p></li></ul><hr><h2>Phase 3 — Classic Mode</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> 100 levels</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Level configuration</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Progressive word difficulty</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Length progression</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Frequency progression</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Rare vocabulary progression</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Recently-used word prevention</p></li></ul><hr><h2>Phase 4 — Player Systems</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Authentication</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> User profile</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> XP</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Persistent progression</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Statistics</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Achievements</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Streaks</p></li></ul><hr><h2>Phase 5 — Game Modes</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Daily Challenge</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Practice Mode</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Timed Mode</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Infinite Mode</p></li></ul><hr><h2>Phase 6 — Advanced Gameplay</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Word Lifeline</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Reveal Letter</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Striking Clue</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Adaptive difficulty</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Advanced Word DNA</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Vocabulary learning cards</p></li></ul><hr><h2>Phase 7 — Production</h2><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" disabled=""> Automated tests</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Security review</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Performance optimization</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Responsive testing</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> API documentation</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Production deployment</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Monitoring</p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Final documentation</p></li></ul><hr><h1>Future Possibilities</h1><p>Potential future features include:</p><ul><li><p>Adaptive vocabulary recommendations</p></li><li><p>Personalized difficulty</p></li><li><p>Spaced repetition</p></li><li><p>Vocabulary revision sessions</p></li><li><p>Pronunciation</p></li><li><p>Audio word pronunciation</p></li><li><p>Etymology</p></li><li><p>Example sentences</p></li><li><p>Synonym challenges</p></li><li><p>Antonym challenges</p></li><li><p>Word association games</p></li><li><p>Vocabulary streaks</p></li><li><p>Advanced achievements</p></li><li><p>Offline gameplay</p></li><li><p>Custom word packs</p></li><li><p>Category-specific challenges</p></li><li><p>Classroom/educational mode</p></li><li><p>Teacher-created vocabulary sets</p></li><li><p>Multiplayer challenges</p></li></ul><p>These features are not required for the current core implementation.</p><hr><h1>Learning Philosophy</h1><p>The project is built around the idea that vocabulary learning should happen naturally through gameplay.</p><p>Instead of presenting vocabulary as a list to memorize:</p><pre><code class="language-text">Word
Definition
Memorize</code></pre><p>the game creates a cycle:</p><pre><code class="language-text">Encounter
    ↓
Guess
    ↓
Struggle
    ↓
Receive Context
    ↓
Solve
    ↓
Understand
    ↓
Remember</code></pre><p>The player encounters increasingly challenging words through repeated gameplay rather than through a traditional vocabulary lesson format.</p><hr><h1>Design Philosophy Summary</h1><p>Hangman Reimagined is built around four principles:</p><h3>1. Simple Core</h3><p>The underlying game should remain easy to understand.</p><h3>2. Intelligent Difficulty</h3><p>Vocabulary should become harder based on meaningful language characteristics.</p><h3>3. Strategic Assistance</h3><p>Hints and lifelines should help the player without simply solving the game for them.</p><h3>4. Learning Through Play</h3><p>Every difficult word should become an opportunity to expand vocabulary.</p><hr><h1>Project Status</h1><p><strong>Status: In Development</strong></p><p>The project is actively evolving across:</p><ul><li><p>Gameplay</p></li><li><p>Vocabulary processing</p></li><li><p>Classic progression</p></li><li><p>Player systems</p></li><li><p>Game modes</p></li><li><p>Backend architecture</p></li><li><p>Database persistence</p></li><li><p>UI/UX</p></li><li><p>Testing</p></li></ul><p>Features may change as the game is tested and refined.</p><hr><h1>Contributing</h1><p>Contributions are welcome.</p><p>Before creating a pull request:</p><ol><li><p>Create a dedicated feature branch.</p></li><li><p>Keep changes focused.</p></li><li><p>Follow the existing architecture.</p></li><li><p>Add tests for new gameplay logic.</p></li><li><p>Avoid unnecessary dependencies.</p></li><li><p>Do not commit secrets.</p></li><li><p>Verify that the application builds successfully.</p></li><li><p>Update documentation when introducing significant behavior changes.</p></li></ol><hr><h1>License</h1><p>The final project license should be selected after reviewing the licensing requirements of:</p><ul><li><p>Third-party libraries</p></li><li><p>Vocabulary datasets</p></li><li><p>Word databases</p></li><li><p>Fonts</p></li><li><p>Icons</p></li><li><p>Images</p></li><li><p>Other external assets</p></li></ul><p>Third-party vocabulary resources remain subject to their respective licenses and terms.</p><hr><h1>Final Concept</h1><p>Hangman Reimagined takes a familiar game and builds a complete vocabulary experience around it.</p><p>The gameplay remains simple:</p><pre><code class="language-text">See the word.
Guess the letters.
Complete the word.</code></pre><p>But the experience grows with the player:</p><pre><code class="language-text">Level 1
   ↓
Common Vocabulary
   ↓
Level 20
   ↓
Broader Vocabulary
   ↓
Level 50
   ↓
Uncommon Vocabulary
   ↓
Level 80
   ↓
Rare / Specialized Vocabulary
   ↓
Level 100
   ↓
Hardcore Expert</code></pre><p>The ultimate goal is not simply to achieve a higher score.</p><p>It is to encounter words you did not know, figure them out, and leave the game knowing a little more than when you started.</p><p><strong>Guess the word. Learn the word. Master the vocabulary.</strong></p><pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>