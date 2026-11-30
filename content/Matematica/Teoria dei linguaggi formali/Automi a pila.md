---
aliases:
  - Automi a pila
---

> [!premessa]+ Premessa
> 
> Ciao! Se è la prima volta che capiti su questo sito, ti consiglio di consultare la [pagina principale](index.md) di questo _Giardino Digitale_ per scoprire meglio cos'è e come navigarlo.
> 
> Lo stato di questa nota è al momento: 🔴 <font color="#FF7F7F">_Bozza_</font>.

---

Facciamo un riassunto di quel che abbiamo visto finora:
- Per i [linguaggi regolari](Espressioni%20regolari.md#^definizione-linguaggio-regolare), abbiamo visto che gli automi%% Link %% ([DFA](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-deterministico-dfa), [NFA](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-non-deterministico-nfa) ed [$\varepsilon$-NFA](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-non-deterministico-con-e-transizioni-enfa)) forniscono un _approccio riconoscitivo_%% link %% per la loro descrizione, mentre le [espressioni regolari](Espressioni%20regolari.md#^definizione-espressione-regolare-regex) forniscono un _approccio generativo_%% Link %%.
- Per i [linguaggi liberi](Grammatiche%20libere%20dal%20contesto.md#^definizione-linguaggio-libero), abbiamo visto che le [grammatiche libere](Grammatiche%20libere%20dal%20contesto.md#^definizione-grammatica-libera-dal-contesto) forniscono un _approccio generativo_%% link %% per la loro descrizione.

|                                       | **[Linguaggi regolari](Espressioni%20regolari.md#^definizione-linguaggio-regolare)**                                                                                                                                                                                                                                                    | **[Linguaggi liberi](Grammatiche%20libere%20dal%20contesto.md#^definizione-linguaggio-libero)**            |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| **Approccio riconoscitivo%% Link %%** | Automi%% Link %% ([DFA](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-deterministico-dfa), [NFA](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-non-deterministico-nfa) ed [$\varepsilon$-NFA](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-non-deterministico-con-e-transizioni-enfa)) | ???                                                                                                        |
| **Approccio generativo%% link %%**    | [Espressioni regolari](Espressioni%20regolari.md#^definizione-espressione-regolare-regex)                                                                                                                                                                                                                                               | [Grammatiche libere](Grammatiche%20libere%20dal%20contesto.md#^definizione-grammatica-libera-dal-contesto) |

Ebbene, quel che ci manca ora è trovare un approccio riconoscitivo%% Link %% per i [linguaggi liberi](Grammatiche%20libere%20dal%20contesto.md#^definizione-linguaggio-libero): ecco che qui entrano in gioco gli _automi a pila_.

L'idea di base è, essenzialmente, creare una pila LIFO%% link %% di [simboli](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) che si possono aggiungere con un _push_%% link %% e levare con un _pop_%% link %% e verificare se la pila%% Link %% è completamente vuota alla fine della lettura della [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa).

> [!definizione]+ Definizione: automa a pila (PDA)
> 
> Un **automa a pila** (**PDA**, dall'inglese _**P**ush **D**own **A**utomaton_) è una [settupla](Teoria%20degli%20insiemi.md#^definizione-tupla)
> 
> $$
> \mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle
> $$
> 
> dove:
> - $Q = \{ q_0, q_1, \ldots, q_m \}$ è un insieme finito%% link %% di **stati**,
> - $\Sigma = \{ a_0, a_1, \ldots, a_n \}$ è un [alfabeto](Teoria%20dei%20linguaggi%20formali.md#^definizione-alfabeto) detto **alfabeto di input**,
> - $\Gamma = \{ b_0,b_1,\ldots, b_m \}$ è un [alfabeto](Teoria%20dei%20linguaggi%20formali.md#^definizione-alfabeto) detto **alfabeto della pila**,
> - $\delta \colon Q \times (\Sigma \cup \{ \varepsilon \}) \times \Gamma \to \mathcal{P}(Q \times \Gamma^*)$ è una [funzione](Funzioni.md#^definizione-funzione) detta **funzione di transizione fra stati**,
> - $q_0 \in Q$ è uno stato detto **stato iniziale**,
> - $Z_0 \in \Gamma$ è un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) detto **simbolo iniziale** e
> - $F \subseteq Q$ è un [insieme](Teoria%20degli%20insiemi.md#^definizione-insieme) di stati detti **stati finali**.
^definizione-automa-a-pila-pda

> [!esempio]- Esempio di PDA
> 
> Definiamo un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) in grado di riconoscere le [stringhe](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) del formato $\text{a}^n\text{b}^n$:
> 
> $$
> \mathcal{P} = ({\color{#7F7FFF} \{ q_0,q_1,q_2 \} }, {\color{#7FFF7F} \{ \text{a},\text{b} \} }, {\color{#FF7F7F} \{ \text{A}, Z_0 \} }, \delta, {\color{#7F7FFF} q_0 }, {\color{#FF7F7F} Z_0 }, {\color{#7F7FFF} \{ q_2 \} })
> $$
> 
> La [funzione di transizione fra stati](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\delta$ è definita nel seguente modo:
> 
> 1. $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{A}Z_0 })$,
> 2. $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{AA} })$,
> 3. $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} Z_0 })$,
> 4. $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \text{A} })$,
> 5. $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$ e
> 6. $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_2 }, {\color{#FF7F7F} Z_0 })$,
> 
> dove ogni transizione:
> - effettua un $\text{push}$ se il [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#FF7F7F} b_0 \in \Gamma }$ viene **aggiunto** alla [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) della pila (es. $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{A}Z_0 })$ in cui ${\color{#FF7F7F} \text{A} }$ viene aggiunto a ${\color{#FF7F7F} Z_0 }$),
> - effettua un $\text{pop}$ se il [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#FF7F7F} b_0 \in \Gamma }$ viene **rimosso** alla [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) della pila (es. $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$ in cui ${\color{#FF7F7F} \text{A} }$ viene rimosso) e
> - non effettua un'azione se la [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) della pila rimane invariata (es. $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_2 }, {\color{#FF7F7F} Z_0 })$).
> 
> Possiamo riassumere le transizioni descritte prima nel seguente modo:
> - Per le transizioni 1 e 2, se si è nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ e viene letto un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#7FFF7F} \text{a} }$ quando il [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) in cima alla pila è rispettivamente ${\color{#FF7F7F} Z_0 }$ (per la transizione 1) o ${\color{#FF7F7F} \text{A} }$ (per la transizione 2), allora viene fatto un $\text{push}$ sulla pila e viene aggiunta una ${\color{#FF7F7F} \text{A} }$.
> - Per le transizioni 3 e 4, se si è nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ si può passare spontaneamente allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ quando il [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) in cima alla pila è rispettivamente ${\color{#FF7F7F} Z_0 }$ (per la transizione 1) o ${\color{#FF7F7F} \text{A} }$ (per la transizione 2), identificato dalla lettura della [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$.
> - Per la transizione 5, se si è nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ e viene letto un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#7FFF7F} \text{b} }$ quando il [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) in cima alla pila è ${\color{#FF7F7F} \text{A} }$, allora viene fatto un $\text{pop}$ sulla pila e viene rimossa una ${\color{#FF7F7F} \text{A} }$.
> - Per la transizione 6, se si è nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ si può passare spontaneamente allo [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$ quando il [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) in cima alla pila è ${\color{#FF7F7F} Z_0 }$, identificato dalla lettura della [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$.
> 
> In questo modo, se per ogni ${\color{#7FFF7F} \text{a} }$ viene fatto un $\text{push } { \color{#FF7F7F} \text{A} }$ e per ogni ${\color{#7FFF7F} \text{b} }$ viene fatto un $\text{pop } { \color{#FF7F7F} \text{A} }$, a fine lettura si otterrà nella pila solo il [simbolo iniziale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ solo se il numero di $\text{push } { \color{#FF7F7F} \text{A} }$ e di $\text{pop } { \color{#FF7F7F} \text{A} }$ sarà uguale, ossia se si saranno lette tante ${\color{#7FFF7F} \text{a} }$ quante sono le ${\color{#7FFF7F} \text{b} }$, confermando così di essere davanti a una [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) del formato $\text{a}^n\text{b}^n$.
> 
> Vediamo per esempio cosa succede con la lettura della stringa $\text{aabb}$:
> 1. Partiamo dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ con la pila vuota contenente solo il [simbolo iniziale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$:
> 	![esempio-di-pda-1.drawio](esempio-di-pda-1.drawio.svg)
> 2. Per la transizione 1 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{A}Z_0 })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ possiamo leggere una ${\color{#7FFF7F} \text{a} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$:
> 	![esempio-di-pda-2.drawio](esempio-di-pda-2.drawio.svg)
> 3. Per la transizione 2 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{AA} })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{a} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$:
> 	![esempio-di-pda-3.drawio](esempio-di-pda-3.drawio.svg)
> 4. Per la transizione 4 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \text{A} })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo fare una transizione spontanea tramite la [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$ e passare allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-4.drawio](esempio-di-pda-4.drawio.svg)
> 5. Per la transizione 5 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{b} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-5.drawio](esempio-di-pda-5.drawio.svg)
> 6. Per la transizione 5 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{b} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-6.drawio](esempio-di-pda-6.drawio.svg)
> 7. Per la transizione 6 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_2 }, {\color{#FF7F7F} Z_0 })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ possiamo fare una transizione spontanea tramite la [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$ e passare allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$:
> 	![esempio-di-pda-7.drawio](esempio-di-pda-7.drawio.svg)
> 8. Abbiamo consumato tutta la [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $\text{aabb}$ e siamo arrivati nello [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$, quindi viene riconosciuta:
> 	![esempio-di-pda-8.drawio](esempio-di-pda-8.drawio.svg)
> 
> Ecco una rappresentazione completa di tutte le transizioni%% (clicca sull'immagine per ingrandire) %%:
> 
> ![esempio-di-pda.drawio](esempio-di-pda.drawio.svg)
^esempio-di-pda

Anche per i [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) siamo in grado di poterli rappresentare sia [graficamente](Automi%20a%20pila.md#^rappresentazione-grafica-di-un-pda) che in [forma tabellare](Automi%20a%20pila.md#^notazione-tabella-di-transizione-di-un-pda).

> [!notazione]+ Notazione: rappresentazione grafica di un PDA
> 
> Un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda)
> 
> $$
> \mathcal{P} = \langle {\color{#7F7FFF} Q }, {\color{#7FFF7F} \Sigma }, {\color{#FF7F7F} \Gamma }, \delta, {\color{#7F7FFF} q_0 }, {\color{#FF7F7F} Z_0 }, {\color{#7F7FFF} F } \rangle
> $$
> 
> si può rappresentare graficamente esattamente [come si fa per i DFA](Teoria%20degli%20automi.md#^rappresentazione-grafica-di-un-dfa), ma adattiamolo alla nuova [funzione di transizione fra stati](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-deterministico-dfa)
> 
> $$
> \delta \colon {\color{#7F7FFF} Q } \times {\color{#7FFF7F} (\Sigma \cup \{ \varepsilon \}) } \times {\color{#FF7F7F} \Gamma } \to \mathcal{P}({\color{#7F7FFF} Q } \times {\color{#FF7F7F} \Gamma^* })
> $$
> 
> Ogni transizione sarà rappresentata da una freccia che collega i due stati legati dalla [funzione di transizione fra stati](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-deterministico-dfa) ed etichettata con un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#7FFF7F} a_0, a_1, \ldots, a_n, \varepsilon \in \Sigma \cup \{ \varepsilon \} }$ seguito da una virgola e dal [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#FF7F7F} b_0,b_1,\ldots,b_m \in \Gamma }$ che deve essere presente in cima alla pila in quel momento e, se durante la transizione viene effettuata un'azione sulla pila, viene aggiunto all'etichetta la dicitura $\colon \text{push } {\color{#FF7F7F} b_0 }$ o $\colon \text{pop } {\color{#FF7F7F} b_0 }$ dove ${\color{#FF7F7F} b_0 }$ è un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) in ${\color{#FF7F7F} \Gamma }$.
> 
> Per esempio, la rappresentazione grafica dell'esempio di prima sarà la seguente:
> 
> ![notazione-rappresentazione-nfa](notazione-rappresentazione-nfa.svg)
^rappresentazione-grafica-di-un-pda

> [!notazione]+ Notazione: tabella di transizione di un PDA
> 
> Un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda)
> 
> $$
> \mathcal{P} = \langle {\color{#7F7FFF} Q }, {\color{#7FFF7F} \Sigma }, {\color{#FF7F7F} \Gamma }, \delta, {\color{#7F7FFF} q_0 }, {\color{#FF7F7F} Z_0 }, {\color{#7F7FFF} F } \rangle
> $$
> 
> si può rappresentare in forma tabellare esattamente [come si fa per i DFA](Teoria%20degli%20automi.md#^notazione-tabella-di-transizione-di-un-dfa), segnando nella tabella, accanto agli [stati](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) verso cui avviene la transizione seguiti da una virgola e dal [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) ${\color{#FF7F7F} b_0,b_1,\ldots,b_m \in \Gamma }$ che deve essere presente in cima alla pila in quel momento, anche [l'eventuale etichetta dell'azione sulla pila](Automi%20a%20pila.md#^rappresentazione-grafica-di-un-pda), ossia la dicitura $\colon \text{push } {\color{#FF7F7F} b_0 }$ o $\colon \text{pop } {\color{#FF7F7F} b_0 }$ dove ${\color{#FF7F7F} b_0 }$ è un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) in ${\color{#FF7F7F} \Gamma }$.
> 
> Per esempio, [il PDA dell'esempio della rappresentazione grafica](Automi%20a%20pila.md#^rappresentazione-grafica-di-un-pda)
> 
> ![notazione-rappresentazione-nfa](notazione-rappresentazione-nfa.svg)
> 
> sarà rappresentato così:
> 
> | **Stato**                    | ${\color{#7FFF7F} \mathbf{a} }$                                                                                                                                                                         | ${\color{#7FFF7F} \mathbf{b} }$                                                                     | $\boldsymbol{{\color{#7FFF7F} \varepsilon }}$                                                             |
> | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
> | $\to {\color{#7F7FFF} q_0 }$ | ${\color{#7F7FFF} q_0 }, {\color{#FF7F7F} Z_0 }\colon \text{push } {\color{#FF7F7F} \text{A} }$<br>${\color{#7F7FFF} q_0 }, {\color{#FF7F7F} \text{a} }\colon \text{push } {\color{#FF7F7F} \text{A} }$ |                                                                                                     | ${\color{#7F7FFF} q_1 }, {\color{#FF7F7F} Z_0 }$<br>${\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \text{A} }$ |
> | ${\color{#7F7FFF} q_1 }$     |                                                                                                                                                                                                         | ${\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \text{A} }\colon \text{pop } {\color{#FF7F7F} \text{A} }$ | ${\color{#7F7FFF} q_2 }, {\color{#FF7F7F} Z_0 }$<br>${\color{#7F7FFF} q_2 }, {\color{#FF7F7F} \text{A} }$ |
> | $*{\color{#7F7FFF} q_2 }$    |                                                                                                                                                                                                         |                                                                                                     |                                                                                                           |
^notazione-tabella-di-transizione-di-un-pda

Dotiamoci ora di uno strumento comodo per specificare completamente la configurazione di un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) in un dato momento del processo di riconoscimento di una [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa): la [_descrizione istantanea_](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda).

> [!definizione]+ Definizione: descrizione istantanea di un PDA
> 
> Dato un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle$, una **descrizione istantanea di $\mathcal{P}$** in un dato momento è una [tripla](Teoria%20degli%20insiemi.md#^definizione-tupla) $\langle q,w,\alpha \rangle$ dove:
> - $q \in Q$ è lo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) in cui si trova $\mathcal{P}$ in quel dato momento,
> - $w \in \Sigma^*$ è la parte rimanente ancora da riconoscere della [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $u \in \Sigma^*$ in input (e cioè $w$ è una [sottostringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-sottostringa-di-una-stringa) o, meglio ancora, un [suffisso](Teoria%20dei%20linguaggi%20formali.md#^definizione-suffisso-di-una-stringa) di $u$) in quel dato momento e
> - $\alpha \in \Gamma^*$ è il contenuto della pila in quel dato momento.
^definizione-descrizione-istantanea-di-un-pda

> [!esempio]- Esempi di descrizioni istantanee
> 
> Riprendiamo l'[esempio del PDA](Automi%20a%20pila.md#^esempio-di-pda) con cui abbiamo letto la [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $\text{aabb}$ e facciamo una [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di ogni transizione:
> 1. Partiamo dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ con la pila vuota contenente solo il [simbolo iniziale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$:
> 	![esempio-di-pda-1.drawio](esempio-di-pda-1.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_0, \text{aabb}, Z_0 \rangle 
> 	$$
> 2. Per la transizione 1 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{A}Z_0 })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ possiamo leggere una ${\color{#7FFF7F} \text{a} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$:
> 	![esempio-di-pda-2.drawio](esempio-di-pda-2.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_0, \text{abb}, \text{A}Z_0 \rangle 
> 	$$
> 3. Per la transizione 2 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{AA} })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{a} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$:
> 	![esempio-di-pda-3.drawio](esempio-di-pda-3.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_0, \text{bb}, \text{AA}Z_0 \rangle 
> 	$$
> 4. Per la transizione 4 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \text{A} })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo fare una transizione spontanea tramite la [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$ e passare allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-4.drawio](esempio-di-pda-4.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_1, \text{bb}, \text{AA}Z_0 \rangle 
> 	$$
> 5. Per la transizione 5 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{b} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-5.drawio](esempio-di-pda-5.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_1, \text{b}, \text{A}Z_0 \rangle 
> 	$$
> 6. Per la transizione 5 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{b} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-6.drawio](esempio-di-pda-6.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_1, \varepsilon, Z_0 \rangle 
> 	$$
> 7. Per la transizione 6 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_2 }, {\color{#FF7F7F} Z_0 })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ possiamo fare una transizione spontanea tramite la [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$ e passare allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$:
> 	![esempio-di-pda-7.drawio](esempio-di-pda-7.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_2, \varepsilon, Z_0 \rangle 
> 	$$
> 8. Abbiamo consumato tutta la [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $\text{aabb}$ e siamo arrivati nello [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$, quindi viene riconosciuta:
> 	![esempio-di-pda-8.drawio](esempio-di-pda-8.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento finale rimane ancora
> 	$$
> 	\langle q_2, \varepsilon, Z_0 \rangle 
> 	$$
> 	perché non ci sono state nuove transizioni.
^esempi-di-descrizioni-istantanee

I passaggi da una [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) all'altra (cioè le descrizioni delle [transizioni del PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda)) si esprimono sotto forma di [_mosse_](Automi%20a%20pila.md#^definizione-mossa-di-un-pda).

> [!definizione]+ Definizione: mossa di un PDA
> 
> Dato un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle$, la [relazione binaria](Relazioni%20tra%20insiemi.md#^definizione-relazione-n-aria)
> 
> $$
> \vdash_\mathcal{P}\, \in (Q \times \Sigma^* \times \Gamma^*)^2 
> $$
> 
> tra due [descrizioni istantanee](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $I,J \in Q \times \Sigma^* \times \Gamma^*$ è detta **mossa da $\boldsymbol{I}$ a $\boldsymbol{J}$** ed è definita come segue:
> 
> $$
> \begin{cases}
> \langle q, aw, X\beta \rangle \vdash_\mathcal{P} \langle p, w, \alpha\beta \rangle & \text{se } (p,\alpha) \in \delta(q,a,X) \\
> \langle q, w, X\beta \rangle \vdash_\mathcal{P} \langle p, w, \alpha\beta \rangle & \text{se } (p,\alpha) \in \delta(q,\varepsilon,X)
> \end{cases}
> $$
> 
> Quando dal contesto si può evincere il [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P}$ a cui ci si sta riferendo, si può anche scrivere semplicemente $\vdash$.
^definizione-mossa-di-un-pda

> [!example] Esempi di mosse di un PDA
> 
> Riprendiamo l'[esempio del PDA](Automi%20a%20pila.md#^esempio-di-pda) con cui abbiamo letto la [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $\text{aabb}$ [scrivendone le descrizioni istantanee](Automi%20a%20pila.md#^esempi-di-descrizioni-istantanee) e scriviamo anche le [mosse](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) tra le varie [descrizioni istantanee](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda):
> 1. Partiamo dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ con la pila vuota contenente solo il [simbolo iniziale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$:
> 	![esempio-di-pda-1.drawio](esempio-di-pda-1.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_0, \text{aabb}, Z_0 \rangle 
> 	$$
> 2. Per la transizione 1 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{A}Z_0 })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ possiamo leggere una ${\color{#7FFF7F} \text{a} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$:
> 	![esempio-di-pda-2.drawio](esempio-di-pda-2.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_0, \text{abb}, \text{A}Z_0 \rangle 
> 	$$
> 	La [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuata in questa [transizione](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è:
> 	$$
> 	\langle q_0, \text{aabb}, Z_0 \rangle \vdash_\mathcal{P} \langle q_0, \text{abb}, \text{A}Z_0 \rangle 
> 	$$
> 3. Per la transizione 2 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \text{a}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_0},{\color{#FF7F7F} \text{AA} })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{a} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$:
> 	![esempio-di-pda-3.drawio](esempio-di-pda-3.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_0, \text{bb}, \text{AA}Z_0 \rangle 
> 	$$
> 	La [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuata in questa [transizione](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è:
> 	$$
> 	\langle q_0, \text{abb}, \text{A}Z_0 \rangle \vdash_\mathcal{P} \langle q_0, \text{bb}, \text{AA}Z_0 \rangle 
> 	$$
> 4. Per la transizione 4 $\delta({\color{#7F7FFF} q_0},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \text{A} })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_0 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo fare una transizione spontanea tramite la [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$ e passare allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-4.drawio](esempio-di-pda-4.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_1, \text{bb}, \text{AA}Z_0 \rangle 
> 	$$
> 	La [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuata in questa [transizione](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è:
> 	$$
> 	\langle q_0, \text{bb}, \text{AA}Z_0 \rangle \vdash_\mathcal{P} \langle q_1, \text{bb}, \text{AA}Z_0 \rangle 
> 	$$
> 5. Per la transizione 5 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{b} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-5.drawio](esempio-di-pda-5.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_1, \text{b}, \text{A}Z_0 \rangle 
> 	$$
> 	La [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuata in questa [transizione](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è:
> 	$$
> 	\langle q_1, \text{bb}, \text{AA}Z_0 \rangle \vdash_\mathcal{P}  \langle q_1, \text{b}, \text{A}Z_0 \rangle 
> 	$$
> 6. Per la transizione 5 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \text{b}}, {\color{#FF7F7F} \text{A} }) = ({\color{#7F7FFF} q_1 }, {\color{#FF7F7F} \varepsilon })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} \text{A} }$ possiamo leggere una ${\color{#7FFF7F} \text{b} }$ e fare un $\text{push } { \color{#FF7F7F} \text{A} }$ rimanendo nello [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$:
> 	![esempio-di-pda-6.drawio](esempio-di-pda-6.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_1, \varepsilon, Z_0 \rangle 
> 	$$
> 	La [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuata in questa [transizione](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è:
> 	$$
> 	 \langle q_1, \text{b}, \text{A}Z_0 \rangle \vdash_\mathcal{P} \langle q_1, \varepsilon, Z_0 \rangle 
> 	$$
> 7. Per la transizione 6 $\delta({\color{#7F7FFF} q_1},{\color{#7FFF7F} \varepsilon}, {\color{#FF7F7F} Z_0 }) = ({\color{#7F7FFF} q_2 }, {\color{#FF7F7F} Z_0 })$, dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_1 }$ avendo in cima alla pila il [simbolo](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#FF7F7F} Z_0 }$ possiamo fare una transizione spontanea tramite la [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) ${\color{#7FFF7F} \varepsilon }$ e passare allo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$:
> 	![esempio-di-pda-7.drawio](esempio-di-pda-7.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento è:
> 	$$
> 	\langle q_2, \varepsilon, Z_0 \rangle 
> 	$$
> 	La [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuata in questa [transizione](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è:
> 	$$
> 	\langle q_1, \varepsilon, Z_0 \rangle \vdash_\mathcal{P} \langle q_2, \varepsilon, Z_0 \rangle 
> 	$$
> 8. Abbiamo consumato tutta la [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $\text{aabb}$ e siamo arrivati nello [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) ${\color{#7F7FFF} q_2 }$, quindi viene riconosciuta:
> 	![esempio-di-pda-8.drawio](esempio-di-pda-8.drawio.svg)
> 	La [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) di questo momento finale rimane ancora
> 	$$
> 	\langle q_2, \varepsilon, Z_0 \rangle 
> 	$$
> 	perché non ci sono state nuove transizioni.
> 
> La sequenza completa delle [mosse](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) effettuate dal [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) è quindi:
> 
> $$
> \begin{aligned}
> &\langle q_0,\text{aabb},Z_0\rangle\\
> &\vdash_{\mathcal P}
> \langle q_0,\text{abb},\text{A}Z_0\rangle\\
> &\vdash_{\mathcal P}
> \langle q_0,\text{bb},\text{AA}Z_0\rangle\\
> &\vdash_{\mathcal P}
> \langle q_1,\text{bb},\text{AA}Z_0\rangle\\
> &\vdash_{\mathcal P}
> \langle q_1,\text{b},\text{A}Z_0\rangle\\
> &\vdash_{\mathcal P}
> \langle q_1,\varepsilon,Z_0\rangle\\
> &\vdash_{\mathcal P}
> \langle q_2,\varepsilon,Z_0\rangle
> \end{aligned}
> $$
> 
> La lista completa di [mosse](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) che si possono effettuare partendo dalla [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $\langle q_0, \text{aabb}, Z_0 \rangle$ è
> 
> $$
> \begin{array}{ccccc}
> {\color{#FF7F7F} \langle q_0, aabb, Z_0 \rangle }
> & \vdash &
> \langle q_1, aabb, Z_0 \rangle
> & \vdash &
> \langle q_2, aabb, Z_0 \rangle
> \\
> {\color{#FF7F7F} \top }
> \\
> {\color{#FF7F7F} \langle q_0, abb, aZ_0 \rangle }
> & \vdash &
> \langle q_1, abb, aZ_0 \rangle
> \\
> {\color{#FF7F7F} \top }
> \\
> {\color{#FF7F7F} \langle q_0, bb, aaZ_0 \rangle }
> & {\color{#FF7F7F} \vdash } &
> {\color{#FF7F7F} \langle q_1, bb, aaZ_0 \rangle }
> \\
> && {\color{#FF7F7F} \top }
> \\
> && {\color{#FF7F7F} \langle q_1, b, aZ_0 \rangle }
> \\
> && {\color{#FF7F7F} \top }
> \\
> && {\color{#FF7F7F} \langle q_1, \varepsilon, Z_0 \rangle }
> & {\color{#FF7F7F} \vdash } &
> {\color{#FF7F7F} \langle q_2, \varepsilon, Z_0 \rangle }
> \end{array}
> $$
> 
> dove:
> - le mosse verticali $\top$ corrispondono alla lettura di un [simbolo](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo) dalla [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) di input,
> - le mosse orizzontali $\vdash$ corrispondono a [transizioni spontanee](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) (cioè letture di una [stringa vuota](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa-vuota) $\varepsilon$) e
> - in <font color="#FF7F7F">rosso</font> è segnata la sequenza di [mosse](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) che abbiamo effettuato noi e che ci porta a una consumazione completa della [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) di input $\text{aabb}$.

> [!definizione]+ Definizione: chiusura riflessiva e transitiva di una mossa di un PDA
> 
> Dato un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle$, la [relazione binaria](Relazioni%20tra%20insiemi.md#^definizione-relazione-n-aria)
> 
> $$
> \vdash^*_\mathcal{P}\, \in (Q \times \Sigma^* \times \Gamma^*)^2 
> $$
> 
> è la **chiusura riflessiva%% link %% e transitiva%% Link %% della [mossa](Automi%20a%20pila.md#^definizione-mossa-di-un-pda) $\boldsymbol{\vdash_\mathcal{P}}$** tra due [descrizioni istantanee](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) ed è definita come segue:
> 
> $$
> \begin{cases}
> I \vdash_\mathcal{P}^* I \\
> I \vdash_\mathcal{P}^* K \land K \vdash_\mathcal{P}^* J \implies I \vdash_\mathcal{P}^* J \\
> \end{cases}
> $$
> 
> date tre [descrizioni istantanee](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $I,J,K \in Q \times \Sigma^* \times \Gamma^*$.
> 
> Quando dal contesto si può evincere il [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P}$ a cui ci si sta riferendo, si può anche scrivere semplicemente $\vdash^*$.
^definizione-chiusura-riflessiva-e-transitiva-di-una-mossa-di-un-pda

In un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle$ possiamo riconoscere le [stringhe](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) (ovviamente dopo averle consumate completamente, cioè dopo aver letto tutti i loro [simboli](Teoria%20dei%20linguaggi%20formali.md#^definizione-simbolo)) in due modi:
1. controllando lo [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda), cioè se lo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) in cui si trova il [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P}$ alla fine della lettura della [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) è uno [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda), a prescindere dal contenuto della sua [pila in quel momento](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) o
2. controllando la [pila](Automi%20a%20pila.md#^definizione-automa-a-pila-pda), cioè se la [pila](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) del [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P}$ alla fine della lettura della [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) è vuota, a prescindere dallo [stato](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) in cui si trova in quel momento.

|                                   | **Stato**                                                                                     | **Contenuto della pila**                           |
| --------------------------------- | --------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| **Riconoscendo per stato finale** | Deve essere uno [stato finale](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $q \in F$ | Ininfluente                                        |
| **Riconoscendo per pila vuota**   | Ininfluente                                                                                   | Deve essere vuota (cioè deve essere $\varepsilon$) |

> [!definizione]+ Definizione: linguaggio riconosciuto da un PDA per stato finale
> 
> Dato un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle$, il **linguaggio riconosciuto** (o **accettato**) **per stato finale** $L(\mathcal{P})$ da $\cal P$ è il [linguaggio formale](Teoria%20dei%20linguaggi%20formali.md#^definizione-linguaggio-formale) dato dalla [chiusura di Kleene](Teoria%20dei%20linguaggi%20formali.md#^definizione-chiusura-di-kleene-su-un-alfabeto) $\Sigma^*$ in cui, per ogni [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $w \in \Sigma^*$, esiste una [chiusura riflessiva e transitiva di mosse](Automi%20a%20pila.md#^definizione-chiusura-riflessiva-e-transitiva-di-una-mossa-di-un-pda) $\vdash_\mathcal{P}^*$ che dalla [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $\langle q_0,w,Z_0 \rangle$ permette di ottenere la [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $\langle q,\varepsilon,\alpha \rangle$ con $q \in F$ [stato finale](Teoria%20degli%20automi.md#^definizione-automa-a-stati-finiti-deterministico-dfa):
> 
> $$
> L(\mathcal{P}) = \{ w \in \Sigma^* \mid \langle q_0,w,Z_0 \rangle \vdash_\mathcal{P}^* \langle q,\varepsilon,\alpha \rangle \land q \in F \}
> $$
^definizione-linguaggio-riconosciuto-da-un-pda-per-stato-finale

> [!definizione]+ Definizione: linguaggio riconosciuto da un PDA per pila vuota
> 
> Dato un [PDA](Automi%20a%20pila.md#^definizione-automa-a-pila-pda) $\mathcal{P} = \langle Q, \Sigma, \Gamma, \delta, q_0, Z_0, F \rangle$, il **linguaggio riconosciuto** (o **accettato**) **per pila vuota** $L(\mathcal{P})$ da $\cal P$ è il [linguaggio formale](Teoria%20dei%20linguaggi%20formali.md#^definizione-linguaggio-formale) dato dalla [chiusura di Kleene](Teoria%20dei%20linguaggi%20formali.md#^definizione-chiusura-di-kleene-su-un-alfabeto) $\Sigma^*$ in cui, per ogni [stringa](Teoria%20dei%20linguaggi%20formali.md#^definizione-stringa) $w \in \Sigma^*$, esiste una [chiusura riflessiva e transitiva di mosse](Automi%20a%20pila.md#^definizione-chiusura-riflessiva-e-transitiva-di-una-mossa-di-un-pda) $\vdash_\mathcal{P}^*$ che dalla [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $\langle q_0,w,Z_0 \rangle$ permette di ottenere la [descrizione istantanea](Automi%20a%20pila.md#^definizione-descrizione-istantanea-di-un-pda) $\langle q,\varepsilon,\varepsilon \rangle$:
> 
> $$
> L(\mathcal{P}) = \{ w \in \Sigma^* \mid \langle q_0,w,Z_0 \rangle \vdash_\mathcal{P}^* \langle q,\varepsilon,\varepsilon \rangle \}
> $$
^definizione-linguaggio-riconosciuto-da-un-pda-per-stato-finale

%% 
esempio: riconoscitore di stringhe $ww^R$ slide 12 di 3.4
%%

%%
Esercizio 1: definire PDA per riconoscere i seguenti linguaggi, usare l'accettazione per stato finale o per pila vuota, a seconda di cosa è più conveniente:
1. $\{ \text{a}^n\text{b}^{2n} \mid n \ge 0 \}$
2. $\{ \text{a}^{2n}\text{b}^n \mid n \ge 0 \}$
3. $\{ \text{a}^m\text{b}^n \mid 0 \le m \le n \}$
4. $\{ \text{a}^m\text{b}^n \mid 0 \le n \le m \}$
5. $\{ w2w^R \mid w \in \{ 0,1 \}^* \}$
%%

%%
Esercizio 2: determinare tutte le mosse possibili dell'automa riconoscitore di stringhe $ww^R$ a partire dalla descrizione istantanea $\langle q_0, 0110, Z_0 \rangle$, usando uno schema analogo a quello dell'esempio con tutte le mosse possibili. 
%%

---

> [!fonti]+ Fonti
> 
> - 🏫 Corso di Laurea in Informatica (`L-31 R`) presso l'Università di Torino:
>     - Corso di _Linguaggi Formali e Traduttori_ (`INF0344`), A.A. 2026-27 ([pagina Moodle](https://informatica.i-learn.unito.it/course/view.php?id=3735)):
> 		- Prof. Jeremy James Sproston, slide del corso:
> 			- [3.4 - _Automi a pila_](https://informatica.i-learn.unito.it/pluginfile.php/518900/mod_folder/content/0/3-4_pda.pdf).
