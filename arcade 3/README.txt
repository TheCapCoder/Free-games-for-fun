MOSSBEARD ARCADE  (rename it in CONFIG at the top of index.html)
==================================================================

WHAT'S IN THIS FOLDER
  index.html            the arcade page (cards for every game, full-screen player)
  games/gnomageddon.html, echolocked.html, hearthwood.html   the games
  Every file is self-contained. No build step, no server code.

HOW TO PUT IT ONLINE (pick one, all free)
  - Netlify Drop: drag this whole folder onto app.netlify.com/drop
  - GitHub Pages: push the folder to a repo, enable Pages
  - itch.io: zip this folder (index.html at the top level), upload as an HTML5 game
  Open index.html through a web address (or a local server), not by double-clicking the file,
  because browsers block the player frame on file:// addresses.

HOW TO ADD A NEW GAME (about 2 minutes)
  1. Drop the new game's html file into games/ (e.g. games/mynewgame.html)
  2. Open index.html and add ONE object to the GAMES list (copy an existing one):
       {id:'mynewgame', title:'My New Game', blurb:'One or two sentences.',
        tags:['Puzzle'], color:'#ff9ad0', glow:'rgba(255,154,208,.4)',
        file:'games/mynewgame.html', controls:'Arrow keys', added:'2026-12-01'}
  3. Thumbnail (pick one):
       - img:'thumbs/mynewgame.png'  (a 320x200 screenshot you drop into a thumbs/ folder)
       - art:'key'  (paint your own animated one: add TH.key = (g,w,h,t) => {...} next to the others)
       - nothing (an automatic gradient with an icon; set icon:'\uD83C\uDFAE' to choose the emoji)
  4. Delete or edit the "Next cabinet" placeholder entry (soon:true) when you launch something.
  The NEW badge shows for 3 weeks after the "added" date. Once you have 6+ games, tag filter
  chips appear automatically. Cards show "Level X" style progress if you add a prog:() function.

LINKS TO SHARE
  Every game has its own deep link: yoursite.com/#echolocked opens the arcade with that game running.
  Great for posting one game at a time on social media.

COFFEE LINK
  Set CONFIG.coffee in index.html. The coffee buttons inside every game (and the arcade footer)
  use it automatically when games run inside the arcade.

IF YOU WANT A GAME TO WORK ON ITS OWN TOO
  The games still run standalone. To make their "Other games by me" button open the arcade when
  played outside it, set LINKS.games to your arcade address near the top of each game's script.

MAKING A NEW GAME PLAY NICELY WITH THE ARCADE (optional)
  - "Other games" button:  parent.postMessage({arcade:'home'},'*')   returns to the arcade
  - Coffee button:         parent.postMessage({arcade:'coffee'},'*')  opens the coffee link
