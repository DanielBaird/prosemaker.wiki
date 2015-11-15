ProseMaker
==========
*dynamically assembling prose content*

Introduction
------------

ProseMaker starts with a source document and transforms it to produce an
output document.  The way the source document is transformed depends on
instructions in the document itself, and also on data supplied to
ProseMaker.  You can use ProseMaker to write a single source document that
can be customised to a variety of situations by supplying different data.
For example, with a single carefully written source document, you can
produce reports describing (in natural prose) annual variations in rainfall
for different cities, by supplying ProseMaker with each city’s rainfall data.

In this source document you can see \[\[conditions]] and {{placeholders}}:

> In your local area you can expect \[\[zdensity < 2]]very few zombies\[\[zdensity >= 2]]{{zdensity}} zombies per square kilometre\[\[always]].  In a straight-line pursuit you \[\[zspeed > 4]]will need to run, and\[\[zspeed <= 4]] can escape at a walking pace, although\[\[always]] you must always anticipate dead ends and zombie ambushes.

> If caught, a zombie bite can lead to conversion in as little as {{incubation}} day{{incubation, plural}}.

That source document will produce different results based on the data supplied.  The table below shows possible data sets and the corresponding output documents.

___________________
```
zdensity   = 10
zspeed     =  7
incubation =  1
```
> In your local area you can expect 10 zombies per square kilometre.  In a straight-line pursuit you will need to run, and you must always anticipate dead ends and zombie ambushes.
> If caught, a zombie bite can lead to conversion in as little as 1 day.

___________________
```
zdensity   = 1.2
zspeed     = 3
incubation = 6
```
> In your local area you can expect very few zombies.  In a straight-line pursuit you can escape at a walking pace, although you must always anticipate dead ends and zombie ambushes.
> If caught, a zombie bite can lead to conversion in as little as 10 days.

___________________

ProseMaker transforms the source document by substituting placeholders with data values, and by including and excluding parts of the document according to specified conditions.  Each of these transformations are described in following sections.


Placeholder substitution
------------------------

### Simple substitution

A ProseMaker source document includes placeholders wrapped in two sets of  braces or curly brackets, e.g. "This sentence includes a {{placeholder}}."  If the data supplied to ProseMaker includes a data item named placeholder, the curly brackets and the word 'placeholder' will all be replaced with the value of that data item.  If there is no data item named placeholder, no substitution will be made, and the curly brackets and (nonexistent) data item name will show up in the output document.

Substitution only occurs when the name matches exactly.  If your source document includes {{placeholder}}, and your data is a single data item named place, no substitution will be made.

Some examples:
___________________
> This sentence has a {{placeholder}}.

```
placeholder = word
```

> This sentence has a word.

___________________
> This sentence has a {{thingy}}holder.

```
thingy = place
```

> This sentence has a placeholder.

___________________
> Unmatched {{placeholder}}s stay.

```
thingy = place
```

> Unmatched {{placeholder}}s stay.

___________________

### Multiple round substitutions

You can put placeholders inside other placeholder names, so substituting a value can create another valid substitution.  ProseMaker will keep making substitutions until there are no data names that match.  This can let you pick a data item to use based on the value of another data item; for example, if your source document includes:

> Today you have to wake up at {{alarm_{{daytype}}_time}} sharp!

And your data include:
```
name
value
daytype
weekday
alarm_weekday_time
6am
alarm_weekend_time
9am
```
ProseMaker will replace {{daytype}}, which means the document will contain {{alarm_weekday_time}}.  That's a valid placeholder, so ProseMaker will then replace {{alarm_weekday_time}} with the correct value.  The final output document will be:
> Today you have to wake up at 6am sharp!

If you change the value of your daytype data item to weekend, you'll get "9am" in the result.

### Substituting with transformations

Normally a placeholder will drop exactly the value of the data item into your output document.  Transformations let you change what the placeholder produces, for example by rounding off a number.  Transformations are listed after the data item name with a comma between, like this: {{data_item, transformation}}.  Some transformations are configurable, and your configuration comes after the name of the transformation.  For example you can turn some number of days into a round number of weeks with {{days, roundup 7}}, which will round days upwards to the next multiple of 7.

If you ask for a transformation that ProseMaker doesn’t recognise, the entire placeholder will be left in the document unchanged, just like if you use an item name that doesn’t exist.

The transformations available in ProseMaker are listed below.

#### Absolute value

{{placeholder, absolute}} will be replaced with the absolute value of placeholder.  If placeholder is non-numeric, no replacement will occur.

#### Rounding

{{placeholder, round}}
{{placeholder, round 0.1}}
If placeholder is numeric, these will be replaced with the value of placeholder, rounded to the units specified, or to 1 if no units are given.  When there are two equally correct answers like {{1.5, round}} the round transformation will round toward an even result.
{{placeholder, roundup}}
{{placeholder, roundup 0.1}}
{{placeholder, rounddown}}
{{placeholder, rounddown 0.1}}
These transformations allow rounding up and down; roundup rounds away from zero, so negative numbers round “up” to a number with a larger absolute value; conversely rounddown rounds toward 0, so negative numbers round “down” to a number with a smaller absolute value.
If placeholder is non-numeric, no replacement will occur.

#### Pluralisation

{{placeholder, plural}}
{{placeholder, plural en}}
{{placeholder, plural people person}}
Make correct pluralisation easier.  The value if placeholder must be numeric for plural to do a substitution at all.  With no options, plural will result in nothing at all if placeholder equals 1, and a lower case ‘s’ if placeholder is any other number.
You can add an option to change the plural ‘s’ to something else, e.g. You own {{oxen_count}} ox{{oxen_count, plural en}}.
You can also add a second option to change the output in the singular case, for example octop{{cephalopod_count, plural i us}}.  Your source document might be more readable if you use this two-option version to supply singular and plural versions of the whole word, for example {{oxen_count}} {{oxen_count, plural oxen ox}}.

#### Direction of change

{{placeholder, change}}
{{placeholder, change gain}}
{{placeholder, change gain loss}}
{{placeholder, change "rise to" "fall to" "remain at"}}

Make describing changes easier.  The value if placeholder must be numeric for change to do a substitution at all.  With no options, change will result in ‘increase’ if placeholder is more than 0, ‘decrease’ if placeholder is less than 0, and ‘change’ if placeholder equals 0.

You can add up to three options to change the words used to something else.  The first option overrides the increase output; a second option will override the decrease output; and a third option will override the no-change output.  E.g. This player is a {{avg_score_with - avg_score_without, change valuable tolerated accepted}} member of the team.

```
Chaining transformations
Listing multiple transformations works the way you expect.  The transformations are applied left to right, each transforming the result of the previous.
For example, the source document:
To remain healthy, zombies need to eat approximately {{brain_consumption, round}} brain{{brain_consumption, round, plural}} per day.
Given data that includes brain consumption = 1.1, this will result in:
To remain healthy, zombies need to eat approximately 1 brain per day.
Given data that includes brain consumption = 4.7, this will result in:
To remain healthy, zombies need to eat approximately 5 brains per day.
Mathematical operations
arithmetic in placeholders works with literal numbers and data item names, and gives you the answer as you would expect:***~
{{ a + b }} {{ a - b }} {{ a * b }} {{ a / b }}

Selective inclusion
As well as substitutions, a ProseMaker source document can contain conditions.  Conditions let you determine whether a fragment of your source document will be included in the output document.
A condition appears in a document wrapped in two sets of square brackets [[like this]].  The stuff inside the brackets needs to be a condition like [[rainfall > 100]] or [[size <= max_size]]. ProseMaker works out the answer to the condition; if true, the following document content will be included in the output.  If false, the following content will not be included.  The condition applies to document content through to the next condition in your source document.  That can be a single letter, or many pages.
The simplest conditions are [[always]] which always includes the following content, and [[never]] which will hide the following content from the output.  ProseMaker will act as if your document starts with an [[always]] condition, so a source document can include no conditions at all and all its content will show up in the output document.
Simple comparators
Most conditions compare data items, either with other data items or with numbers you provide.  ProseMaker supports common comparators like < for is-less-than and == for is-equal-to.  Note that the is-equal-to comparator is two equal signs, and the is-not-equal-to comparator != has a single equals sign.  A table later in this document lists all comparators.
The two things being compared can be numbers or data item names.
Range comparators
Sometimes report content discussing a 5mm increase in rainfall needs to be different than that discussing a 500mm increase.  To address these situations, ProseMaker supports more expressive conditions with range comparators that let you test for conditions like is-much-less-than.  These comparators let you supply a number to say how different the values can be.
For example the is-much-less-than operator is <diff<, where diff is the amount you think of as “much” less than.  So the condition [[92 <15< 100]] is true if 92 is less than 100 by more than 15; it’s not, so this condition would hide the following content.  The is-approximately-equal-to operator is =diff=, so the condition [[37.1 =0.4= 36.8]] is true if 37.1 is within 0.4 units of 36.8 (it is, so this condition would include the content that followed it).  All the supported range comparators are defined in the table later in this document.
Although you can use range comparators to compare data value names and literal numbers, the range part must be a literal number.  It can not be a data item name.
Ranges can be percents
The difference amount in a range comparator can be a literal number like =12=, or a percentage like =25%=.  This might help you to determine when a change is “important”.  The percentage is always applied to the second number to determine the condition.  That means conditions that use percentage ranges can give different answers if you flip the numbers being compared.  For example [[79 =25%= 100]] is true, because a range of 25% around 100 is (75 … 125), which includes 79.  Conversely, [[100 =25%= 79]] is false, because a range of 25% around 79 is (59.25 ... 98.75), which doesn’t include 100.
Comparators list
The table below lists the valid comparators for ProseMaker.
Comparator
True if..
Notes
Aaa == Bbb
Aaa is exactly equal to Bbb


Aaa != Bbb
Aaa is not exactly equal to Bbb


Aaa > Bbb
Aaa is greater than Bbb


Aaa >= Bbb
Aaa is greater than or exactly equal to Bbb


Aaa < Bbb
Aaa is less than Bbb


Aaa <= Bbb
Aaa is less than or exactly equal to Bbb


Aaa <dd< Bbb
Aaa is less than Bbb by more than dd; equivalent to:
Aaa < (Bbb - dd)


Aaa <dd= Bbb
Aaa is less than Bbb by at most dd; equivalent to:
(Aaa < Bbb) and (Aaa >= (Bbb - dd))
if Aaa is equal to Bbb, then (Aaa <dd= Bbb) will be false.
Aaa =dd= Bbb
Aaa is within dd of Bbb; equivalent to:
(Aaa >= (Bbb - dd)) and (Aaa <= (Bbb + dd))


Aaa =dd> Bbb
Aaa is more than Bbb by at most dd; equivalent to:
(Aaa > Bbb) and (Aaa <= (Bbb + dd))
if Aaa is equal to Bbb, then (Aaa =dd> Bbb) will be false.
Aaa >dd> Bbb
Aaa is more than Bbb by more than dd; equivalent to:
Aaa > (Bbb + dd)


Aaa >dd< Bbb
Aaa is NOT within dd of Bbb.  The opposite of:
Aaa =dd= Bbb



It may be easier to understand ProseMaker’s range comparators with this ASCIIart diagram, which illustrates where Aaa can fall on the number line relative to Bbb for each condition to be true.  Note particularly where the endpoints of the range are included, and where they are excluded; generally a range comparator does not include the endpoint closest to the second number in the comparison (Bbb).




        Aaa <dd< Bbb               Aaa =dd= Bbb                 Aaa >dd> Bbb
  _  _ ______/\_____   _________________/\__________________   ______/\______ _  _
                    \ /                  :                  \ /
                      :                  :                  :
                      :  Aaa <dd= Bbb    :   Aaa =dd> Bbb   :
                      :_______/\________ : _______/\________:
                      /                 \:/                 \
                      :                  :                  :
<=====================|==================|==================|======================>
                   Bbb - dd             Bbb              Bbb + dd
                      :                  :                  :




Combining comparators with and and or
You can create a complex condition by combining comparisons with and and or.  For example [[temp_in_C > 35 and humidity_percent > 80]] will be true if it’s hot and sticky, and if [[fuel_left_L < 1 OR tyre_pressure < 10]] is true, you probably aren’t going to make it to work on time.
You can type ands and ors with capital letters if you like.  You must have a space before and after.  If you use multiple ands and ors in one condition ProseMaker will work out all the and parts first, then the or parts.
***

Providing data to ProseMaker
ProseMaker expects data to be provided as a set of name and value pairs.  Each pair is referred to as a data item; a data item has a name and a value.
Names can be any sequence of the letters A to Z in upper and lower case, digits from 0 to 9, and the underscore character _.  In addition, names can’t start with a digit.
The case is important, so SomeValue and somevalue are considered different data item names (however, I recommend you avoid confusion by not using data items that differ only by capitals).
Values can be almost anything – numbers, words, or entire paragraphs.  Many of the comparisons and manipulations ProseMaker does only applies to numbers, but those that make sense can apply to word-type data items~.  For example [[rubbish_day == “Monday”]] will do what you expect~.
```
