# General Principles 

We represent construction at the sentence, phrase and word level. Constructions at higher level of complexity (i.e., textual level constructions) are not represented in our resource, for now. 


Formally a construction form is defined as a set of directed, acyclic, labeled graphs with construction components as nodes and relations as edges. 

The format was chosen to maximize compatibility with UD notation, in a way that constructions formalized with our notation can be (semi-)automatically matched on UD-parsed sentences. 

For clarity’s sake, we will refer to each element of a construction as a “token”, but our notion of token can apply below the word level (i.e., to prefixes or morphological roots in the case of morphological constructions). For example, in the morphological construction simil-N, the two constructional elements simil and N are both tokens of this construction 

 

# Form
Following CONLL-X format and inspired by [UD formalization](https://universaldependencies.org/format.html), annotations are encoded in plain text files (UTF-8) that contain three types of lines: 

Token lines containing the annotation of a component/token/node in 17 fields separated by single tab characters; see below. 

Blank lines marking end of construction. 

Construction-level comments starting with hash (#). Comment lines occur at the beginning of construction, before token lines. 

More specifically, construction level comments include the Name of the construction and a string representing the function (see “Cxn - formalization (function)”) 

Constructions consist of one or more token lines, and word lines contain the following fields: 

## ID:  

Token index, uppercase alphabetic letter starting at A for each new construction; may be a range; for tokens containing sub-word information (i.e. morphological decomposition), ID is formed by the letter of the derived token and an integer starting at 1 for each subcomponent of the token. 

 

## FORM:  

superficial form 

 

## LEMMA:  

Lemma or stem of word form.  

 

## UPOS:  

As far as word-level is concerned, we refer to [Universal part-of-speech tag](https://universaldependencies.org/u/pos/index.html). In order to define sub-word elements, we define the following taxonomy: 
PREFIXOID 
COMBFORM 
AFFIX 


## FEATS:  

List of morphological features from the [universal feature inventory](https://universaldependencies.org/u/feat/index.html) or from a defined [language-specific extension](https://universaldependencies.org/ext-feat-index.html); underscore if not available. 


## HEAD:  

Syntactic head of the current word, which is either a value of ID or zero (0). 


## DEPREL:  

As for the UPOS case, we stick to [Universal dependency relation](https://universaldependencies.org/u/dep/index.html) to the HEAD ([root](https://universaldependencies.org/u/dep/root.html) iff HEAD = 0) or a defined language-specific subtype of one for the sentence-syntactic level. 

For sub-word morphological relations, we use the following set of relations: 

case/m - per i casi di composizione tipo “capostazione” 

mod/m - per i casi di composizione tipo “altopiano” 

coord/m -  per i casi di composizione tipo “cassapanca” 

 

TODO: aggiungere per casi di derivazione 

Comp/m? 



In the case of exocentric constructions (e.g. “giorno dopo giorno”), we further specify the root relation by adding the expected syntactic role after a semicolon. We can therefore have root:advmod, root:csubj  etc...  

 
## REQUIRED:  

Encodes whether the token has to be obligatorily expressed (valued as 1) in the construction or can be omitted (valued as 0) 



## EXCLUSION: 

This field codes whether there is some value that has to be excluded from the matching. 

Generally, it can be expressed as: 

COLUMN_NAME=value1,value2... 

Or 

IDENTIFIER=value1,value2 (this is the case of dependencies, for instance saying that a verb has to be intransitive implies that there can be no “obj” relation starting from the verb. We express this by the identifier “CHILDREN:DEPREL” 

 

## ONTOCLASS: 

 

## SEMROLE:  

AKTIONSART? 

 

## ADJACENCY: 

The field refers to the linear adjacency of tokens within the sentence. It is filled with either a value of ID or _ for "any". The ID refers to the token left-adjacent to the one in object. 

 

## IDENTITY: 

Some constructions require co-indexication to be satisfied. In order to properly account for this, we replicate the format of the FEATS field with field names as features and ID as values. 

 

Example: if token with ID “C” has to have the same FORM of token with ID “A”, the value will be FORM=A (think of “tessuto non tessuto”)  

 



In accordance with CoNLL-U guidelines, the fields must additionally meet the following constraints: 

Fields must not be empty. 

Fields other than FORM and LEMMA must not contain space characters. 

Underscore (_) is used to denote unspecified values in all fields except ID.  

Double slash (//) denotes that the field is not applicable to the specific token. 

In cases where multiple possibilities can apply (e.g., UPOS can have two possible values, NOUN or VERB for instance), these are concatenated by means of a comma 

 

# FUNCTION 

For each construction, a natural language string that briefly defines the function of the construction. The string can include references to specific tokens (in the form of ref:tok_ID) that allow to link the function definition to actual construction instances. 

# LINK