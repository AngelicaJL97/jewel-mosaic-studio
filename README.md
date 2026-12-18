💎 Jewel Mosaic Studio

Ett avkopplande och taktilt 2D-pusselspel i Diamond Painting-stil där du sorterar gnistrande pärljuveler efter färg för att avslöja dolda pixelkonstverk!

Spela direkt i webbläsaren utan reklam, utan tidspress och med automatisk sparning.

✨ Funktioner

50 unika nivåer (låsta i stigande ordning): Börja med handgjorda motiv som Grand Pinwheel, Royal Heart och Cyber Cat och lås upp allt större och mer komplexa mönster (från 32×32 upp till 42×42 rutor med upp till 12 ädelstensfärger).

Ultra-fina runda pärljuveler: Nedsänkta, färgkodade målfack och fasetterade diamanter som lyser upp bilden när de låses på plats.

Dynamisk juvelhållare (32 → 64 platser): Börja med 32 upplåsta platser i den temporära hållaren nedtill. Varje gång du slutför en hel färg på brädet låses +4 nya platser upp (upp till max 64)!

Smart kluster- och tap-styrning:

Rent tap-läge med mjuka, GPU-accelererade flyganimationer.

Lyfter sammanhängande färggrupper i alla 8 riktningar (inklusive diagonalt).

Fyller på färger direkt utifrån den ruta du klickar på och undviker att lämna ensamma juveler kvar när endast en del av en grupp flyttas.

Hjälpmedel & mysiga ljudeffekter: Innehåller Ångra (Undo), Tips (Hint), Blanda (Shuffle), Återställ (Reset) samt inbyggda ljud via Web Audio API.

Automatisk sparning: Dina avklarade banor och ljudinställningar sparas lokalt i webbläsaren via localStorage.

🎮 Hur man spelar

Välj en färggrupp: Tryck på en pärljuvel på brädet för att markera hela den sammanhängande färggruppen (eller tryck på en juvel nere i hållaren).

Placera ut:

Tryck på ett tomt nedsänkt fack i samma färg uppe i motivet för att låsa fast pärlorna och avslöja konstverket.

Tryck på en ledig plats i hållaren nedtill för att tillfälligt parkera gruppen och frilägga facken under den.

Lås upp fler platser: När alla fack av en viss färg är klara öppnas +4 extra platser i hållaren nedtill!

Klara banan: Fyll hela motivet för att låsa upp nästa nivå i galleriet.

🚀 Publicera via GitHub Pages

Spelet är byggt i en enda fristående HTML-fil (jewel_mosaic_studio.html), vilket gör det superenkelt att driftsätta:

Skapa ett nytt Public-repository på GitHub.

Ladda upp jewel_mosaic_studio.html och döp om den till index.html.

Gå till Settings → Pages.

Under Build and deployment, välj Deploy from a branch, branch main och mapp / (root).

Klicka på Save – klart!

🛠️ Teknik

HTML5 / CSS3 / Vanilla JavaScript (Allt i en fil)

Tailwind CSS (via CDN)

Web Audio API för taktila ljudeffekter

LocalStorage för lokal sparning av framsteg
