---
title: "C# Advent 2026 - A C# 15 Carol Medley"
author: sadukie
date: "2026-12-05T08:00:00.000Z"
description: "For C# Advent 2026, Sadukie sings through C# 15 one carol at a time - union types, closed hierarchies, labeled break and continue, and more."
tags: cs-advent dotnet csharp
image: /assets/images/2026-csadvent/carol-medley.jpg
image_alt: "A C# 15 Carol Medley: a music staff in C# major with notes labeled union, closed, with, break and this, on a snowy night background"
takeaways:
  - "C# 15 ships with .NET 11 and adds union types and `closed` class hierarchies. Both give you exhaustive `switch` checks, so the compiler warns you about any case you forget."
  - "Smaller additions: `with(...)` passes constructor arguments into collection expressions, labeled `break`/`continue` jump out of nested loops, and `extension` blocks can now declare indexers."
  - "The memory safety work is the one preview feature in C# 15. It needs `<LangVersion>preview</LangVersion>` and its design is still changing."
---

Every year, C# Advent comes around, and every year, I find a way to make it a little ridiculous. Matt Groves set the tone with [The 12 Days of C# Advent](https://youtu.be/D4udjhRjW4o?si=whw9yBv2f667c-0D) - go watch it, I'll wait. 🎶 Now that you've got a carol stuck in your head, let's keep the music going!

This post is part of [C# Advent](https://csadvent.christmas). In November 2026, Microsoft released .NET 11 and C# 15, and there are some fun gifts under the tree this year. So grab your hot cocoa, warm up those vocal cords, and let's sing through C# 15 one carol at a time.

All of the code in this post targets `net11.0`, where C# 15 is the default language version. No preview flags needed!

## Track 1: Do You Hear What I Hear? - Union Types 🌟

In "Do You Hear What I Hear?", the night wind, the lamb, the shepherd boy, and the king each pass along a message. Sometimes it's a star. Sometimes it's a song. Sometimes it's a child. It's always *one* of those things - never something else.

That's exactly what union types give us. A union says "this value is exactly one of these types," and the compiler holds us to it:

```csharp
public record class Star(string Tail);
public record class Song(string Voice);
public record class Child(string Condition);

public union Sighting(Star, Song, Child);
```

Each case type converts implicitly to the union, so we can build up a collection of sightings without any ceremony:

```csharp
Sighting[] sightings =
[
    new Star("tail as big as a kite"),
    new Song("voice as big as the sea"),
    new Child("shivering in the cold")
];
```

And when we `switch` over a union, we handle each case type - no discard arm required:

```csharp
static string Describe(Sighting sighting) => sighting switch
{
    Star s => $"Do you see what I see? A star, a star, with a {s.Tail}",
    Song s => $"Do you hear what I hear? A song, a song, with a {s.Voice}",
    Child c => $"Do you know what I know? A child, a child, {c.Condition}",
    null => "...silent night, apparently",
};
```

Here's the part I love. If I forget a verse and delete the `Child` arm, the compiler hears what I hear:

```
warning CS8509: The switch expression does not handle all possible values of its input type
(it is not exhaustive). For example, the pattern 'Child' is not covered.
```

It even tells me *which* verse I skipped! 🎤

What's that `null` arm about? A union is a struct under the hood, and a `default` union holds nothing. If we leave out the `null` arm and a default union sneaks in, we get a `SwitchExpressionException` at runtime. A silent night is lovely - a silent crash in production, less so.

## Track 2: O Come, All Ye Faithful - Closed Hierarchies 🏆

"O Come, All Ye Faithful" has a pretty specific guest list: joyful and triumphant. Nobody shows up "mildly annoyed and running late."

Closed hierarchies let us lock down a guest list too. Mark a base class `closed`, and its direct subtypes have to live in the same assembly:

```csharp
public closed record class Faithful;
public record class Joyful(string Name) : Faithful;
public record class Triumphant(string Name, int Trophies) : Faithful;
```

A `closed` class is implicitly abstract, so you can't new up a plain `Faithful`. You have to be joyful or triumphant. (Relatable.)

Since the compiler knows every direct descendant, a switch that handles them all is exhaustive:

```csharp
static string Greet(Faithful faithful) => faithful switch
{
    Joyful(var name) => $"{name} arrives joyful 😊",
    Triumphant(var name, var trophies) => $"{name} arrives triumphant with {trophies} trophies 🏆",
};
```

Forget the triumphant folks, and you get the same `CS8509` warning - this time pointing out that `Triumphant` isn't covered. Before C# 15, we'd add a `_ => throw new UnreachableException()` arm and hope nobody added a `MildlyAnnoyed` subclass in another project. Now the compiler sends the invitations *and* checks the guest list.

**Unions or closed hierarchies?** Unions are great when the case types already exist and don't share a base class - like `Star`, `Song`, and `Child`. Closed hierarchies are great when you own the types and they really are variations of one thing - like the faithful.

## Track 3: Santa Claus Is Coming to Town - Collection Expression Arguments 📜

He's making a list. He's checking it twice. And some kids write to him more than once, with whatever capitalization they felt like that day.

Collection expressions (`[...]`) arrived back in C# 12, but we couldn't pass constructor arguments to them. If we needed a comparer or a capacity, it was back to `new HashSet<string>(StringComparer.OrdinalIgnoreCase)` and friends. In C# 15, a `with(...)` element at the start of a collection expression forwards arguments to the constructor:

```csharp
string[] lettersToSanta = ["Matt", "MATT", "matt", "Sam", "Kevin", "KEVIN", "Michael", "Jeff", "Carey", "Jennifer"];

HashSet<string> list = [with(StringComparer.OrdinalIgnoreCase), .. lettersToSanta];
List<string> checkedTwice = [with(capacity: list.Count * 2), .. list, .. list];

Console.WriteLine($"He's making a list: {string.Join(", ", list)}");
Console.WriteLine($"He's checking it twice: {checkedTwice.Count} checks for {list.Count} kids");
```

Output:

```
He's making a list: Matt, Sam, Kevin, Michael, Jeff, Carey, Jennifer
He's checking it twice: 14 checks for 7 kids
```

Three letters from Matt and two from Kevin, but they each only get one spot on the list. Sorry, fellas - spamming Santa doesn't get you extra presents.

A few rules to keep in mind:

- `with(...)` has to be the **first** element.
- It doesn't work with arrays or spans.
- For interface targets, it's limited - `IList<T>` and `ICollection<T>` accept a capacity, while `IEnumerable<T>`, `IReadOnlyCollection<T>`, and `IReadOnlyList<T>` only accept an empty `with()`.

## Track 4: Jingle Bells - Labeled `break` and `continue` 🛷

Everyone knows the first verse of "Jingle Bells." Fewer people know the second verse, where the horse "got into a drifted bank, and we, we got upsot." Yes, *upsot*. The sleigh crashes. It's a holiday classic!

Getting out of nested loops used to mean Boolean flags, `goto`, or pulling the loops into a method just so you could `return`. In C# 15, we can put a label on a loop and `break` or `continue` that loop directly:

```csharp
string[][] fields =
[
    ["snow", "snow", "laughing", "snow"],
    ["snow", "snow", "snow"],
    ["snow", "drifted bank", "snow", "snow"],
    ["snow", "snow"],
];

sleighRide: for (int field = 0; field < fields.Length; field++)
{
    foreach (var spot in fields[field])
    {
        if (spot == "laughing")
        {
            Console.WriteLine($"Field {field + 1}: laughing all the way... skip to the next field! Ha ha ha!");
            continue sleighRide;
        }

        if (spot == "drifted bank")
        {
            Console.WriteLine($"Field {field + 1}: we got into a drifted bank, and we, we got upsot! 🛷💥");
            break sleighRide;
        }

        Console.WriteLine($"Field {field + 1}: dashing through the {spot}");
    }
}
```

Output:

```
Field 1: dashing through the snow
Field 1: dashing through the snow
Field 1: laughing all the way... skip to the next field! Ha ha ha!
Field 2: dashing through the snow
Field 2: dashing through the snow
Field 2: dashing through the snow
Field 3: dashing through the snow
Field 3: we got into a drifted bank, and we, we got upsot! 🛷💥
```

`continue sleighRide;` skips the rest of the current field and moves on to the next one. `break sleighRide;` ends the whole ride - no flags, no `goto`, no fourth field. A couple of notes:

- The label goes directly on the loop (or `switch`) you want to target.
- `break` can target a loop or a `switch`, but `continue` can only target a loop.
- The IDE0410 analyzer flags the old flag-and-`goto` patterns that a labeled jump could replace. Your old sleigh code is about to get some suggestions.

## Track 5: The Twelve Days of Christmas - Extension Indexers 🎁

Of course I couldn't do a carol medley without "The Twelve Days of Christmas" - especially after Matt's [12 Days of C# Advent](https://youtu.be/D4udjhRjW4o?si=whw9yBv2f667c-0D)!

C# 14 gave us `extension` blocks for extension properties and static extension members. C# 15 adds **extension indexers**, so we can give a type an indexer it never had. `IEnumerable<string>` doesn't have an indexer, so let's give it one that sings the verse for any day:

```csharp
public static class TwelveDaysExtensions
{
    static readonly string[] Ordinals =
        ["first", "second", "third", "fourth", "fifth", "sixth",
         "seventh", "eighth", "ninth", "tenth", "eleventh", "twelfth"];

    extension(IEnumerable<string> gifts)
    {
        public string this[int day]
        {
            get
            {
                var verse = gifts.Take(day).Reverse().ToList();
                if (day > 1)
                {
                    verse[^1] = "and " + verse[^1];
                }

                return $"On the {Ordinals[day - 1]} day of Christmas my true love gave to me: {string.Join(", ", verse)}.";
            }
        }
    }
}
```

Now indexing into our gifts sings the whole verse:

```csharp
IEnumerable<string> trueLoveGifts =
[
    "a partridge in a pear tree", "two turtle doves", "three French hens", "four calling birds",
    "five golden rings", "six geese a-laying", "seven swans a-swimming", "eight maids a-milking",
    "nine ladies dancing", "ten lords a-leaping", "eleven pipers piping", "twelve drummers drumming",
];

Console.WriteLine(trueLoveGifts[5]);
```

Output:

```
On the fifth day of Christmas my true love gave to me: five golden rings, four calling birds, three French hens, two turtle doves, and a partridge in a pear tree.
```

FIIIIVE GOLDEN RIIIINGS! 💍 (You sang that. Don't lie.)

Indexers are instance members, so the `extension` block needs a named receiver - `gifts` in this case. Also, the indexer that's already on the type wins. If `trueLoveGifts` were declared as a `List<string>`, `trueLoveGifts[5]` would use `List<T>`'s own indexer and give us just "six geese a-laying". That's why the variable is declared as `IEnumerable<string>`.

## Bonus Track: Silent Night - Memory Safety 🤫

C# 15 also includes the start of a multi-release effort to redefine memory safety and `unsafe` code. It's the one preview feature in this release - it requires `<LangVersion>preview</LangVersion>` and a feature flag - and the design is still evolving. So for now, it's a silent night. All is calm. I'll come back to this one when it's ready to be sung at full volume.

## Encore

That's the medley:

| Carol | C# 15 Feature |
|---|---|
| Do You Hear What I Hear? | Union types |
| O Come, All Ye Faithful | Closed hierarchies |
| Santa Claus Is Coming to Town | Collection expression arguments |
| Jingle Bells | Labeled `break` and `continue` |
| The Twelve Days of Christmas | Extension indexers |
| Silent Night | Memory safety (preview) |

Union types and closed hierarchies are the big gifts this year - exhaustive switches mean the compiler catches the verse you forgot before your users do. The smaller ones, like `with(...)` and labeled `break`, are stocking stuffers that clean up code we've been writing the long way for years. Thanks to [Matt Groves](https://github.com/mgroves) for starting C# Advent back in 2017 (and for the carol inspiration!), and to [Calvin Allen](https://github.com/CalvinAllen) for helping [keep it going](https://csadvent.christmas/about). Happy holidays! 🎄

## References

- [C# Advent](https://csadvent.christmas)
- [Matt Groves - The 12 Days of C# Advent](https://youtu.be/D4udjhRjW4o?si=whw9yBv2f667c-0D)
- [What's New in C# 15](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)
- [Union types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/union)
- [The `closed` modifier](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/closed)
- [Collection expression arguments](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions#collection-expression-arguments)
- [Jump statements - labeled `break` and `continue`](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements)
- [Extension indexers](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/extension#extension-indexers)
- [My C# Advent 2025 post - St. Nicholas Goodies](https://sadukie.com/2025/12/06/csadvent.html)
- [My C# Advent 2024 post - LINQing Up Christmas](https://sadukie.com/2024/12/06/🎅-linqing-up-christmas-net-9-features-in-action)
