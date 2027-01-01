---
name: ontology-modelling
version: "1.0"
description: Works out what exists in a domain and how it relates (an ontology, concept model or domain vocabulary) by testing each concept for identity, essence, unity and dependence, deciding whether it is a thing, a relation or an attribute, and running every rule against hard cases, while explaining each design principle as it is used; use when asked what should count as one of something in a domain, whether two things are the same one, what kind of thing a label names, how a domain's concepts fit together, or to review or learn ontology design; not for looking up a fact or what a term means (use research), for database schemas or classes (use swe) or for dividing work among owners (use system-design).
---

# Skill: Ontology Modelling

## When Not to Use

- When the task is to design tables, classes, types or an API: use `swe`. An ontology can inform that design; it is settled first and apart
- When the question is who should own or run each part of an organisation, process or service: use `system-design`, whose entity list can start from this skill's output
- When the question is why an outcome keeps happening: use `system-model`
- When the question is a fact or an established definition to look up: use `research`; what it finds can be this skill's cases
- When the concepts are settled and only the wording is hard for readers: use `plain-language`
- When the question is what a dataset can show: use `data-visualization`

---

## Interaction Protocol

**Before starting**, answer from the request and existing material; ask the person only what remains, one question at a time:

1. What domain is this, and which questions must the ontology be able to answer?
2. What is already settled, and who can settle the rest?

Do not ask whether to teach. Teach (Section 7) unless the person has said they want only the result.

**Output style**:

- Write for someone who knows the domain and not the field of ontology. Give each technical term in plain words first, then its name
- State each relation as a sentence between two named things ("Ana borrowed this copy")
- Mark every rule **settled** (decided by whoever can decide it, including what they state as fact about their own domain), **proposed** (your working rule) or **open** (waiting for someone's decision, even where you have suggested an answer). Never mark your own proposal settled
- Link each fact used as a test case to a source, or mark it as from memory

---

## Inputs and Outputs

**Input**: A domain in the person's words, or an existing ontology to review; the questions it must answer; known hard cases  
**Output**: The concepts and relations, each with a rule, its status, and the cases it lets in, keeps out and finds hard; a numbered list of contradictions; the open questions. For a review: each fault with the principle it breaks and the case that shows it  
**Composability**: Use `research` to find what others in the field call and count; pass the result to `swe` for software or `system-design` for an organisation; record a contested choice with `adr`; use `plain-language` when it will be read outside the domain; send unsettled parts to `backlog-manager` as items

---

## 1. Set the Frame

1. Write the one sentence the domain hangs on, naming its main things and relations ("a person borrows a copy of a book from a library").
2. List the questions the ontology must answer. They are its test and its limit: leave out any concept no question needs. There is [no one correct model](https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html) of a domain, only better and worse ones for its questions.
3. Collect hard cases before writing any rule: the thing that happens once, the thing that is renamed, the thing whose members all change, the thing that stops and starts again, the thing two people would name differently.
4. Look up how others in the field divide the same domain, including any published standard. Record where they agree, where they differ and why. Take it as evidence, not as the answer.
5. Keep four things out: the data now held, how it will be stored, how it will be shown, and what is easy to collect. Each describes your records. The ontology describes the domain.

---

## 2. Settle the Concept Before the Word

A concept is what is meant. A term is what some group calls it. One concept can have several terms, and one term can cover several concepts ("book" is a text, a printed object and an order line).

1. Describe the thing without its usual name, then ask which word fits.
2. When an argument will not end, ask each side for a case the other would reject. Different cases mean two concepts under one word: split them.
3. Use a stand-in word, labelled as one, until the concept is settled.

---

## 3. Ask Four Questions of Each Concept

The four come from [OntoClean](https://pubs.dbs.uni-leipzig.de/dc/files/GuarinoWeltyOntoCleanv3.pdf), a method for checking ontologies. It shows what a choice commits you to. It does not make the choice.

| Principle | Ask | What the answer tells you |
|---|---|---|
| **Identity** | What makes this one and that one the same one, now or later? | A rule for counting and for recognising it again. With no answer, you cannot say how many there are |
| **Essence** (rigidity) | Could it stop being this and still exist? | If no (a person), it is a kind of thing. If yes, the word names a role (student), a phase (child) or a passing state (damaged) of something else, and Section 4 places it |
| **Unity** | What holds its parts together as one whole, and where does it end? | What is part of it and what is only near it. Some things have none: an amount of water is not a whole, a lake is |
| **Dependence** | What must exist for this to exist? | A loan needs a borrower and a copy. Roles and relations always depend on something else |

**Keep identity apart from membership.** Membership asks whether something counts as one at all. Identity asks whether two are the same one. Write a rule for each, and never use one as the other. The sign of the mistake is a thing that vanishes when there is only one of it.

**Check every "is a kind of" against the four:**

- A role or phase cannot sit above a kind. Person is not a kind of student, because a person can stop being a student and go on existing. Nor is the role a kind of its own: Section 4 places it as a relation, and its name is shorthand for whoever stands in that relation.
- Two concepts with clashing identity rules cannot be one a kind of the other. Two one-hour lessons are different lessons and the same duration, so a lesson *has* a duration and is not one.
- A whole is not a kind of what it is made of. A lake is made of water.

---

## 4. Place It: Thing, Relation or Attribute

Take the label and ask what would have to change for it to stop being true.

| What would have to change | Place it as | Example |
|---|---|---|
| The thing would cease to exist | A kind of thing (a node) | Person, copy |
| Its connection to some other thing | A relation (an edge) between the two, named with a verb | "Borrower" is a person who *has on loan* a copy |
| A fact about the thing alone, a phase included | An attribute of the thing | A copy's condition; a person's being a child |
| A fact that holds only between the two | An attribute of the relation | The date it was borrowed |

- Suspect every label that hides a second thing. "Cousin", "supplier", "sequel" and "replacement" all need "of what?". Name both ends and the label becomes a relation.
- Give the relation's direction, and say whether it passes along a chain. Ancestor does. Parent does not.
- Turn a relation into a thing of its own when it has to be referred to, has a life of its own (it starts, changes, ends), or joins more than two things. A loan that is renewed and fined is a thing that links a person and a copy. [Guarino, Sales and Guizzardi](https://doi.org/10.1007/978-3-030-00847-5_13) give the reasoning and [W3C](https://www.w3.org/TR/swbp-n-aryRelations/) the patterns.

---

## 5. Write the Rule

1. Write one sentence that lets the right cases in and keeps the wrong ones out. Beneath it list **in**, **out** and **hard**, with at least one case each. Prefer real cases, and mark the ones you invent.
2. Name something the rule excludes that a reasonable person might include. A rule that excludes nothing says nothing.
3. Remove invented numbers. "At least three members" is usually standing in for a reason; find what makes it so (what it was formed for, what it came from, what it does). Keep a number only when it is part of the concept, as two is for a duet.
4. Remove exceptions. When one case needs its own clause, suspect the concept: it is too narrow, it is two concepts, or the rule answers the wrong question from Section 3.
5. Follow each word of the rule to its own rule. Mark a circle (a club is what members belong to, a member is who belongs to a club) and any rule that rests on an open one.

---

## 6. Test It

1. Run every case, old and new, through every rule after each change. A fix for one rule often breaks another.
2. Invent the case that would break the rule, including one with a single instance, one with none left, and one that satisfies two rules at once.
3. Compare rules in pairs. List each contradiction with a number that never changes, and mark it settled when it is. Do not hide one in softer wording.
4. Answer each question from Section 1 using only the written concepts and relations. A question you cannot answer shows a gap; a concept no answer used can go.
5. When a rule and a case disagree and the case is certain, change the rule.

**When a person has to decide**, put one contradiction at a time:

- Give the concrete case first, with names, then the result you propose and what it costs.
- Word the question about the case itself ("Is it still the same group?"), never about your proposal ("Do you agree?").
- Ask one question. Check that a plain "yes" means one thing and a plain "no" means one thing. Two questions in one message fail this check, and so does a case argued for "no" that ends in "do you agree?".
- Take one answer as the answer. Record the decision and its reason, then run step 1.

---

## 7. Teach as You Go

Learning happens on the person's own case, so attach each principle to the decision it just made.

1. The first time a principle decides something, give it two or three sentences: what it asks in plain words, its name, and what it changed here. After that use the name, with a few plain words beside it until the person uses it too.
2. Show the mistake as well as the fix: the rule that looked right, and the case that broke it.
3. When the person wants to learn the method, sometimes give the case and ask for their answer before yours, leaving out the proposal Section 6 asks for. Do this where the principle is already explained and the case is new. It counts as the one question of that message.
4. Close with the principles that did the work, one line each, and one source to read next: [Ontology Development 101](https://protege.stanford.edu/publications/ontology_development/ontology101-noy-mcguinness.html) for a first model built step by step, OntoClean (Section 3) for the four questions, or [Gruber's design criteria](https://tomgruber.org/writing/onto-design.pdf) for judging a finished one.

When the person wants only the result, drop steps 1 to 4 and keep the principle's name beside each decision.

---

## 8. Worked Example: a Lending Library

The sentence: a person borrows a copy of a book from a library. The questions: who has what on loan, which titles are borrowed most, and which groups meet here?

1. **"Book" is two concepts.** Two people borrow the same novel on one day. Did they borrow the same book? Yes and no are both right, so one word is covering two things: the *title* (the text) and the *copy* (the object). *Concept before word.*
2. **First rule for a title:** "what two or more copies have in common". It works until the library buys one copy of something: with no second copy, there is no title. The rule says when two copies are of the same title, and it was being used to say whether a title exists. Two rules fix it. Same title: two copies carry the same text. Is a title at all: someone composed a text. **Proposed.** In: a novel, a handwritten diary. Out: a blank notebook. Hard: a translation. *Identity is not membership.*
3. **"Borrower" looks like a kind of person.** Return the copy and the same person is still there, no longer a borrower. So it is a relation: a person *has on loan* a copy. *Essence.*
4. **That relation has a life.** It has a due date, it can be renewed, and it can run late. It becomes a thing, a *loan*, which needs one person and one copy to exist. The library is reached through the copy, which it owns. *Dependence.*
5. **"Popular title" was going to be "borrowed over 50 times".** Nobody can say why 50. The count is a fact worked out from loans, so it is no kind of title, and "borrowed most" is answered by counting. *No invented numbers.*
6. **A reading group** stays the same group as people join and leave, so it is not the list of its members. *Identity.* What makes its members one whole, and not just people in the same room, is that they agreed to read and meet together. *Unity.* If every member leaves at once and others take the name, nothing above says whether it is the same group, so that is **open**. What to put to the person who decides: "Everyone in the Tuesday group left in May, and in June five new people began meeting under its name. I would call it a new group, which means its history stops in May. Is it still the same group?"
7. **Run the cases again.** A handwritten diary, one copy, never lent: a title (someone composed it), a copy, no loan. Nothing needed an exception.

---

## 9. Review an Existing Ontology

1. Read its questions and cases. Where it has none, write the likely ones and mark them as yours.
2. Try to answer each question with what is written (Section 6 step 4), and flag any concept that describes the records and not the domain (Section 1 step 5).
3. Put every concept through Sections 3 to 5, and every pair of rules through Section 6 step 3.
4. Report each fault as: the concept, the case that breaks it, the principle, and the smallest change that fixes it. Put faults that change what exists ahead of faults of wording.
5. Say which parts hold, and which choices are open because the domain's people have to make them.

---

## Failure Modes

- Using the rule for "are these the same one?" to decide whether something exists, so a thing that occurs once falls out
- Making a kind of thing out of a label that is only true because of some other thing
- Putting a role above the thing that plays it ("Customer" as the parent of "Person")
- Defining a group as its list of members, then saying it stays the same group when they change
- Choosing the word first and defending it, when the disagreement is about two concepts
- Shaping a concept to fit the data held or the page planned
- Settling a definition with a count nobody can give a reason for
- Adding an exception for one case instead of questioning the concept
- Widening a concept until it covers every case and rules nothing out
- Changing one rule without running the other rules' cases again
- Asking a person two things at once, or a question where "no" could mean either answer
- Marking your own proposal as settled, or presenting one choice as the only correct model
- Explaining a principle in the abstract, with no case from the person's domain
