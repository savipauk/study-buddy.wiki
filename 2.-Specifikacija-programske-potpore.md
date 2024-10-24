# Funkcionalni zahtjevi
**Dionici:**
1. Učenici/studenti 
1. Profesori
1. Administratori sustava
1. Razvojni tim

**Aktori i njihovi funkcionalni zahtjevi:**
1. Učenik/student (inicijator) može:
> * odabrati je li učenik ili student
> * unijeti osnovne podatke profila 
>>  * ime, prezime, email, sliku profila, dob, spol, mjesto stanovanja, mjesto školovanja, školovanje, dati vlastiti opis
> * unijeti email i lozinku da bi se prijavili
> * odjaviti se sa platforme
> * obrisati svoj račun
> * pregledati i uređivati svoje podatke
> * označiti interese i predmete za koje traže grupu ili mentora
> * davati recenzije o profesorima čijim su instrukcijama prisustvovali
> * kreirati grupe za učenje - "StudyGroup"-e (u ovu vrstu grupe profesori nemaju pristup)
> > * kreator grupe određuje mjesto, vrijeme, datum, maksimalan broj članova i gradivo radi čijeg učenja se okupljaju
> > * prijavljeni u grupu mogu u nju stavljati materijale (tekst, dokumenti, slike, itd.)
> * zatražiti od profesora instrukcije "jedan na jedan"
> * komunicirati sa drugim učenicima/studentima
> * komunicirati sa profesorima
> * pretraživati objavljene instrukcije 
> > * na temelju vrste instrukcija, gradiva, uzrasta, predmeta, cijene, datuma, vremena, lokacije (ako je fizički susret)
> * mogu prijaviti druge korisnike


2. Profesor (inicijator) može:
> * obaviti registraciju kao profesor
> * unijeti osnovne podatke profila
>> * ime, prezime, email, sliku profila, spol, mjesto stanovanja, mjesto rada, stručnost, cijenu repeticija
> * unijeti email i lozinku da bi se prijavili
> * odjaviti se sa platforme
> * obrisati svoj račun
> * pregledati i uređivati svoje podatke
> * objavljivati dostupne termine za repeticije
> * organizirati "masovne instrukcije" sa učenicima/studentima
> > * određuje mjesto, vrijeme, datum, trajanje, gradivo, maksimalni broj sudionika, cijenu
> > * odrediti krajnji rok za prijavu i minimalni broj sudionika koji se mora prijaviti da bi se instrukcije održale
> > * staviti materijale za instrukcije
> * imati instrukcije "jedan na jedan" sa studentima
> * komunicirati sa učenicima/studentima



3. Administrator sustava (inicijator) može:
> * upravlja aktivnošću profila
> > * gasi profil privremeno ili trajno
> * pregledati profile i objave prijavljenih korisnika te ukloniti neprimjerene objave
4. Baza podataka (sudionik) može:
> * pohranjuje sve podatke o korisnicima i njihovim mogućnostima
> * pohranjuje sve podatke o instrukcijama i grupama za učenje

# Obrasci uporabe
# Dijagrami obrasca uporabe
# Sekvencijski dijagrami


# Ostali zahtjevi
> * Performanse: 
> > * vrijeme učitavanja stranica i odgovora sustava na zahtjeve korisnika mora biti manje od 2 sekunde
> > * sustav mora podržavati barem 5000 istovremenih korisnika bez značajnog pada performansi
> * Sigurnost: 
> > * osjetljivi podaci korisnika moraju biti zaštićeni pristupnim kontrolama i dostupni samo ovlaštenim korisnicima. 
> * Dostupnost: 
> > * sustav mora biti dostupan 99,9% vremena (visoka dostupnost)
> > * redovito održavanje mora biti zakazano u neaktivnim satima kako bi se minimaliziralo vrijeme nedostupnosti
> * Skalabilnost: 
> > * web stranica mora biti lako proširiva kako bi podržala rast broja korisnika i dodatnih funkcionalnosti
> * Upotrebljivost: 
> > * korisničko sučelje mora biti intuitivno i jednostavno za navigaciju, posebno za učenike bez tehničkog iskustva
> > * web stranica mora biti responzivna i prilagođena za mobilne uređaje. 



