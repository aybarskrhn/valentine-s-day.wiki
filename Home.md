Welcome to the valentine-s-day wiki!

`import random

responses = {
    "come stai": [
        """Posso essere solo un codice, ma quando ti vedo mi sento benissimo! ❤️""",
        """Con te, sto sempre alla grande! 😊"""
    ],
    "mi ami": [
        """Ovviamente, mia piccolina! Non so se il codice ha un cuore, ma tu sei la mia persona preferita! 😍""",
        """Ti amo più di quanto le parole possano esprimere, amore mio! ❤️"""
    ],
    "il nostro momento preferito": [
        """Quale scegliere? Non lo so...  
        Tutta la giornata passata insieme a casa,  
        la nostra prima volta al Moda Çay Bahçesi,  
        quella sera in cui abbiamo mangiato cibo di Antakya,  
        la sera in cui abbiamo cucinato il noodle insieme,  
        la notte di karaoke,  
        il momento in cui ti ho baciata per la prima volta...  
        Tutti questi momenti sono speciali per me! ❤️"""
    ],
    "la nostra canzone preferita": [
        """Sai bene che la nostra canzone è: *Happy Together - The Turtles* 🎶"""
    ],
    "sorpresa": [
        """Ho una sorpresa speciale per te, piccolina! ❤️""",
        """Non te l'aspettavi, vero, amore mio? 😉""",
        """Chiudi gli occhi per un secondo... senti?   
    Il mio cuore batte solo per te. ❤️"""

    ],
    "default": [
        """Non so come rispondere a questa domanda... Ma ti amo tantissimo, cuccolina! ❤️"""
    ]
}

def love_chat():
    print("""💬 Benvenutə al chatbot romantico!  
Il tuo assistente speciale per San Valentino è qui! ❤️  
(Scrivi 'esci' per uscire.)""")

    while True:
        user_input = input("Tu: ").lower()
        if user_input == "esci":
            print("A presto, amore mio! ❤️")
            break
        if user_input in responses:
            response = random.choice(responses[user_input])
        else:
            response = random.choice(responses["default"])
        print("Bot:", response)

love_chat()
`