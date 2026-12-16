# Reacti andmevoo veaparandus

Väike Reacti + Vite'i kursuste kataloog. Rakendus sisaldab tahtlikult mitut andmete edastamise ja oleku haldamise viga.

## Käivitamine

Vajalik on Node.js.

```bash
npm install
npm run dev
```

Ava terminalis kuvatud kohalik aadress.

## Ülesanne

Uuri kõigepealt rakenduse failistruktuuri ja komponentide omavahelisi seoseid. Seejärel leia ja paranda vead.

### 1. Kursusekaart

- Kursusekaart peab kuvama kursuse nimetuse, kategooria, kestuse ja taseme.
- Leia, miks osa kursuse andmeid ei ilmu õigesti.

### 2. Filtreerimine

- Otsinguväli peab filtreerima kursusi nime järgi.
- Kategooria valimine peab filtreerima kursusi kategooria järgi.
- Otsing ja kategooriafilter peavad töötama samaaegselt.

### 3. Lemmikud

- Päises kuvatav lemmikute arv peab vastama kursusekaartidel valitud lemmikutele.
- Kursusekaardil lemmikuks märkimine ja eemaldamine peab muutma sama ühist lemmikute nimekirja.

### 4. Rakenduse struktuur

- Uuri üle rakenduse failide ning komponentide struktuur.
- Rakenda kõik parandused/muudatused, mida teeksid.

### 5. Kontroll ja selgitus

Testi vähemalt järgmisi olukordi:
1. Otsi kursust nime osa järgi.
2. Vali kategooria ja kasuta samal ajal otsingut.
3. Lisa kaks kursust lemmikuks.
4. Eemalda üks kursus lemmikutest.
5. Ava ainult lemmikkursuste vaade.
6. Kontrolli, kas päises kuvatav lemmikute arv muutub õigesti.

Esita parandatud projekt, kus README.md failis asub põhjalik selgitus iga leitud vea kohta:
- millises failis viga asus;
- milles probleem seisnes;
- miks see põhjustas vale tulemuse;
- kuidas vea parandasid.

Ole valmis näitama koodis props'ide liikumist, oleku loomist ja muutmist ning Context'i Provider'i ja kasutamist.

Rakendus on meelega vigane. Kõik vead ei pruugi olla ühes failis ning mõned vead mõjutavad teineteist. Kontrolli rakendust pärast iga parandust uuesti.


# // Tehtud parandused //

### Pikk nool (--->) koodi osades siin tähendab muutust ühelt teisele.


### CourseCard.jsx:

Parandused said tehtud ridadel 4, 10, 11,
    
kus sai parandatud nime vead.
    
4 rida: ```export default function CourseCard({ name, category, length, level, id }) { ---> export default function CourseCard({ title, category, duration, level, id }) {```

10 rida: ```<h3>{name}</h3> ---> <h3>{title}</h3>```

11 rida: ```<p className="duration">{length}</p> ---> <p className="duration">{duration}</p>```

### CourseList.jsx:

Parandus sai tehtud real 7,

kus parandasin nime vea.

7 rida: ```<CourseCard key={course.id} id={course.id} courseName={course.title} ---> <CourseCard key={course.id} id={course.id} title={course.title}```

### App.jsx:

Failis lükkasin lahti koodi osi kergemaks loetavuseks. Read ei pruugi kokku minna. Võtsin parandus read oma faili kohta.

Parandused said tehtud ridadel 1, 4, 7, 11, 16, 17, 21, 33, 50. Lõppus olev export on minu lisatud.

1 rida: ```import { useState } from "react"; ---> import { useContext, useState } from "react";```

4 rida: ```import { FavoritesProvider } from "./context/FavoritesContext"; ---> import { FavoritesContext, FavoritesProvider } from "./context/FavoritesContext";```

7 rida: ```export default function App() { ---> function AppContent() {``` 

Export liikus faili lõppu:

    export default function App() {
        return (
            <FavoritesProvider>
                <AppContent />
            </FavoritesProvider>
            );
        }

11 rida:

Lisasin juurde: ```const { favorites } = useContext(FavoritesContext);```

16 rida:

Lisasin juurde: ```const matchesFavorite = !showFavorites || favorites.includes(course.id);```

17 rida:

```return matchesSearch && matchesCategory; ---> return matchesSearch && matchesCategory && matchesFavorite;```

21 rida:

FavoritesProvideri liigutasin lõppus oleva expordis AppContenti ümber. ```<FavoritesProvider><Header /></FavoritesProvider> ---> <Header />```

33 rida:

```onChange={event => setCategory(event.target.value)} ---> onChange={event => setSearch(event.target.value)}```

50 rida:

```<CourseList courses={showFavorites ? visibleCourses.filter(course => false) : visibleCourses} /> ---> <CourseList courses={showFavorites ? visibleCourses.filter(course => false) : visibleCourses} />```

### Styles.css

Muutsin koodi seal loetavamaks. Enam ei ole kõik ühel real.