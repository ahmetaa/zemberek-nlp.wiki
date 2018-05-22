## Dictionary Definition Format

If you want to use your own dictionary, these are the syntax options you can use. This is the general syntax:

    word [P:PRIMARY_POS,SECONDARY_POS ; A:ATTRIBUTE1, ATTRIBUE2 ; Pr:PRONUNCATION ]

### POS

P is used for defining dictionary item's Part of Speech tag. There are Primary and Secondary tags available. 
Some Primary POS values are

    Noun, Adj, Verb, Adv, Pron, Conj, Det, Postp, Interj, Dup

For nouns, usually you do not need to add a `P:Noun` property. System assumes words that does not end with `mek` or `mak` a noun. Such as:

    kalem --> Assumes "kalem [P:Noun]"

If a word ends with `mek` or `mak` system assumes that word is a verb.

    okumak --> Assumes "okumak [P:Verb]"

For some nouns that ends with `mak` or `mek`, `P:Noun` property must be written. Such as

    çomak [P:Noun]
    yumak [P:Noun]

If first letter is capital, it is assumed a proper noun.

    Ankara --> Assumes "Ankara [P:Noun, Prop]"

For abbreviations, `Abbrv` secondary Pos value must be written.

    Tdk [P:Abbrv] --> Assumes "Tdk [P:Noun, Abbrv]"

For all other types, Pos value must be written.

    ekşi [P:Adj]
    ve [P:Conj]
    bu [P:Pron, Demons]  --> Demonstrative Pronoun

However, defining pronouns externally may not work well because most pronoun suffix rules are handled in the code.

## Attributes 

You do not need to add `Voicing` attribute to nouns or adjectives that ends voiceless consonants. For example for word `kitap` System automatically assumes this is a noun and because it ends with `p` it has Voicing attribute. But for single syllable words, system automatically add `NoVoicing` attribute.

    kitap --> assumes "kitap [P:Noun; A:Voicing]". Allows "kitaba"
    top   --> assumes "top [P:Noun; A:NoVoicing]". Prevents "toba"

If default behavior is wrong for a word, "Voicing" or "NoVoicing" attributes must be written. For example,

    bulut [A:NoVoicing]  --> to prevent `buludu`
    turp [A:Voicing]     --> to allow `turbu`

    
