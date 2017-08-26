# Pole wyszukiwania
![fieldsearcher](https://user-images.githubusercontent.com/9617256/29740780-ae616036-8a5e-11e7-9310-83f04109b86f.png)

Służy do wyszukiwania indeksów różnymi sposobami.
## Wyszukiwanie po identyfikatorze
Aby znaleźć indeks, który ma znany nam identyfikator, należy wpisać go w pole wyszukiwania. Trzeba pamiętać, aby rozpoczynał się od znaku _#_.
## Wyszukiwanie po numerze aktu
Wpisując np. `12/1958`, zostanie wyświetlony indeks dwunasty z roku 1958.
## Wyszukiwanie po roku
Wpisując rok, zawsze zostanie pokazany najmniejszy (pierwszy) indeks z tego roku.
## Wyszukiwanie na podstawie danych
Gdy wprowadzimy dowolny ciąg znaków, program zacznie szukać indeksów, które są podobne do wpisanej frazy. Zostanie wybrany ten, który jest najbardziej podobny. Kiedy na początku lub na końcu podamy liczbę, program przeszuka dane z konkretnego roku. Możliwe połączenia:
- `nazwisko imię`
- `nazwisko imię1_imię2`
- `nazwisko imię rok`
- `nazwisko imię1_imię2 rok`
- `rok nazwisko imię`
- `rok nazwisko imię1_imię2`
Przy pomocy znaku `_` można łączyć wyrazy, takie jak imiona czy nazwiska. Na przykład, aby wyszukać Jana Pawła Kowalskiego należy wpisać: `KOWALSKI&nbsp;JAN_PAWEŁ`.

# Wyszukiwarka po numerze aktu
![ansearcher](https://user-images.githubusercontent.com/9617256/29740779-ae5ddfa6-8a5e-11e7-9641-3076a82dd610.png)

Jest to alternatywny sposób wyszukiwania. Wybierając rok, uaktywnia się pole wyboru aktu. Tym sposobem możemy dowiedzieć się jakie są numery aktów w konkretnym roku.