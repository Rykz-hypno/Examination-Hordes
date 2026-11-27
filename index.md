---
layout: default
title: Hordes i Unreal Engine 5
---

# Hordes i Unreal Engine 5
### Hur hanterar man hundratals AI-fiender samtidigt utan att prestandan rasar?

*Examensarbete av Nevzad Elezovic, Yrgo*

<!-- Lägg en GIF eller video av horden här, högst upp. Exempel:
![Horden i rörelse](assets/images/horde.gif)
-->

---

## Innehåll
1. [Inledning](#inledning)
2. [Bakgrund](#bakgrund)
3. [Metod](#metod)
4. [Implementation](#implementation)
5. [Optimering](#optimering)
6. [Resultat](#resultat)
7. [Diskussion](#diskussion)
8. [Slutsats](#slutsats)
9. [Källor](#källor)

---

## Inledning

*[Kort intro: vad är en horde, varför är det intressant/svårt, vad du ville uppnå.]*

**Frågeställning:** Hur kan man optimera spelprestandan och hantera hundratals AI-fiender samtidigt, likt hordmekaniken i Days Gone?

**Mål:** 500+ AI-fiender samtidigt med spelbar bildfrekvens.

## Bakgrund

*[Days Gone och dess hordes. Varför många AI-agenter är dyra i en spelmotor: Tick, animation, skeletal meshes, navigation, kollision osv.]*

## Metod

*[Hur du arbetade: Unreal Engine 5-version, Third Person-template, hur du mätte prestanda (stat fps, stat unit, Unreal Insights), testhårdvara.]*

## Implementation

### Fiendens grund

*[Zombie-klassen, komponenter, liv/skada.]*

### AI och Behavior Trees

*[AI Controller, Blackboard, Behavior Tree – hur zombierna jagar spelaren.]*

```cpp
// Exempel – ersätt med egen kod
void AZombieAIController::OnPossess(APawn* InPawn)
{
    Super::OnPossess(InPawn);
    RunBehaviorTree(BehaviorTree);
}
```

### Spelaren och skjutmekaniken

*[Kort om hur spelaren skadar/dödar fiender.]*

## Optimering

*[Varje teknik du testade som en egen underrubrik, med vad den gjorde för prestandan.]*

### Teknik 1

### Teknik 2

## Resultat

*[Mätvärden – gärna en tabell:]*

| Antal fiender | FPS före optimering | FPS efter optimering |
|---------------|--------------------:|---------------------:|
| 100           |                     |                      |
| 250           |                     |                      |
| 500           |                     |                      |

## Diskussion

*[Vad fungerade, vad fungerade inte, begränsningar, vad du hade gjort annorlunda.]*

## Slutsats

*[Svar på frågeställningen i några meningar.]*

## Källor

- *[Källa 1]*
- *[Källa 2]*
