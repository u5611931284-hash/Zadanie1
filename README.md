# Sprawozdanie: Zadanie nr 1 (Kubernetes)

Repozytorium zawiera rozwiązanie **Zadania nr 1** (rozwinięcie Laboratorium 8) z przedmiotu Programowanie Full-Stack w Chmurze Obliczeniowej.

## 📂 Struktura Plików (Część Obowiązkowa)

Projekt realizuje architekturę trójwarstwową z podziałem na strefy (Node Affinity) i separacją sieciową.

1. **`01-namespaces.yaml`**:
   - Tworzy przestrzenie `frontend` i `backend`.
   - Definiuje **ResourceQuota**.
   - *Uzasadnienie (Pkt F):* Limity CPU (1000m) pozwalają na uruchomienie dokładnie 10 podów frontendu (10 x 100m), co spełnia założenia zadania przy ograniczonych zasobach Minikube.

2. **`02-backend.yaml`**:
   - Deployment `backend` i Pod `my-sql`.
   - **Affinity:** Ustawione na sztywno (`nodeSelector`) na węzeł `minikube-m02` (strefa danych).

3. **`03-frontend.yaml`**:
   - Deployment `frontend`.
   - **Affinity:** Użyto operatora `NotIn`, aby frontend nigdy nie trafił na węzeł z danymi.

4. **`04-netpol.yaml`**:
   - Polityki sieciowe typu "Zero Trust".
   - Frontend nie ma dostępu do bazy danych. Backend ma dostęp do bazy na porcie 3306.

5. **`05-hpa.yaml`**:
   - Autoskaler dla frontendu (zakres 3-10 replik).

---

## 📸 Weryfikacja (Punkt G)

**(TU WSTAW ZRZUT EKRANU: Pody na różnych węzłach - kubectl get pods -o wide)**
> *Potwierdzenie separacji węzłów.*

**(TU WSTAW ZRZUT EKRANU: HPA pod obciążeniem - kubectl get hpa -w)**
> *Potwierdzenie, że autoskaler zwiększa liczbę replik.*

---

## 💡 Część Nieobowiązkowa (Odpowiedzi)

### Pytanie 1: Czy można robić update przy włączonym HPA?
**Odpowiedź:** TAK.
Generalnie to działa tak, że HPA pilnuje tylko liczby replik (`spec.replicas`) w oparciu o obciążenie CPU. Jak robimy update (np. zmieniamy wersję obrazu), to Deployment zajmuje się podmianą podów (tworzy nowy ReplicaSet), ale trzyma się tej liczby replik, którą akurat narzucił HPA. Nie gryzie się to ze sobą.

### Pytanie 2: Parametry strategii RollingUpdate
Żeby spełnić te dwa warunki (zawsze min. 2 pody działają i nie przebijamy limitu 10 podów w namespace), ustawiłbym to tak:

* **`maxSurge: 0`**
* **`maxUnavailable: 1`**

**Dlaczego tak?**
1. **Kwestia limitu (Quota):** Mamy twardy limit na namespace = 10 podów. Jak HPA rozkręci się na maksa (10 podów), to nie możemy stworzyć ani jednego dodatkowego poda "na zakładkę" (Surge), bo Quota od razu zablokuje utworzenie nowego poda. Dlatego `maxSurge` musi być 0. Nowy pod powstanie dopiero, jak stary się skasuje.
2. **Kwestia dostępności (2 pody):** Skoro minimalna liczba replik w HPA to 3, to żeby zawsze działały co najmniej 2, możemy pozwolić sobie na wyłączenie maksymalnie jednego na raz. Dlatego `maxUnavailable: 1`. Wtedy w najgorszym wypadku (przy 3 replikach) mamy 3 - 1 = 2 działające.
