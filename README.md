# Social Photo App

Een webapplicatie waarmee gebruikers foto's kunnen delen met vrienden.
De ontvanger moet eerst een minigame spelen in de browser om de foto
te ontgrendelen. Na het spelen kan de ontvanger een reactie
achterlaten op de foto.

> Dit is een client project. De code is privé op verzoek van de
> opdrachtgever die het project verder ontwikkelt.

---

## Functionaliteiten

### Verzender (via de app)
- Foto versturen naar een andere persoon
- De ontvanger krijgt een link naar een minigame in de browser

### Ontvanger (via de browser)
- Minigame spelen om de foto te ontgrendelen
- Foto bekijken na het voltooien van de minigame
- Reactie achterlaten op de ontvangen foto

---

## Minigames

De minigames zijn geïnspireerd op de stijl van WarioWare, waarbij
elke minigame een eigen visuele stijl heeft. De games draaien
via Unity WebGL direct in de browser, de app zelf is niet
vereist voor de ontvanger.

Elke minigame heeft:
- Zelfgemaakte art, ontworpen in Canva en Piskel
- Originele audio, geproduceerd door een groepslid in FL Studio
- Een eigen visuele stijl passend bij de game

---

## Technologieen & Tools

### Frontend
| Onderdeel       | Technologie                        |
|-----------------|------------------------------------|
| Framework       | React 19 met TypeScript            |
| Build tool      | Vite                               |
| Styling         | Tailwind CSS                       |
| Routing         | React Router                       |
| Authenticatie   | Better Auth Client                 |
| Minigames       | Unity WebGL                        |

### Backend
| Onderdeel       | Technologie                        |
|-----------------|------------------------------------|
| Server          | Express 5 met TypeScript           |
| Authenticatie   | Better Auth                        |
| Database        | PostgreSQL                         |
| ORM             | Drizzle ORM                        |
| Bestandsupload  | Multer                             |
| Beeldverwerking | Sharp                              |
| Runtime         | Node.js                            |

### Games & Assets
| Onderdeel       | Technologie                        |
|-----------------|------------------------------------|
| Game engine     | Unity                              |
| Art             | Canva, Piskel                      |
| Audio           | FL Studio                          |

---

## Mijn bijdrage

Dit was een groepsproject. Mijn specifieke taken waren:

- Backend koppeling tussen de gedeelde foto en de minigame,
  zodat de foto verwerkt wordt binnen de minigame zelf
- Ontwikkeling van meerdere minigames in Unity

---

## Credits

- Audio: groepslid Vince via FL Studio
- Art: zelfgemaakt via Canva en Piskel

---

## Over dit project

Gemaakt door Jorn van den Maagdenberg en groepsleden als project in semester
3 van de opleiding ICT aan Fontys Eindhoven.
