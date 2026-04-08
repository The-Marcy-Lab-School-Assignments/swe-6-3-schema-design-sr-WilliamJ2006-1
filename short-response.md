# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

**Your answer:**
There is repeated information in this table, and breaks the rule of keeping columns atomic.

I would create a patrons, books, checkouts, genres, books_genres and authors table.

Patrons will include the patron_id, name, and email with no references.

Genres will include the genre_id and title with no references.

Authors will include the author_id and name with no references.

Books will include the book_id, title, a reference to an author_id from the authors table.

Books_genres is an association table that includes a books_genres_id, reference to a book_id from books and a reference to a genre_id from genres.

Checkouts is an association table which includes a checkout_id, reference to a book_id from books, and reference to patron_id from patrons.

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

**Your answer:**
Authors to books is an example of a one-to-many relationship as, one author could have many books, while one book should only have one author (in this scenario). An example of a many to many relationship is books to genres, an association table that bridges together books and genres. Many books can have many genres, and Many genres can contain different books.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

**Your answer:**
Referential integrity is a rule to ensure that a table never refers to a non-valid value from a foreign table, tables should always refer to a valid (can be null if allowed) value.

PostgreSQL enforces these rules through foreign key constraints, which tells the child table to reject any foreign key that doesn't exist as a value in the parent table. Because of this constraint, the dependency order of which you create and drop tables. Tables must be built in the order where a table referencing a value from another must come after the creation of the table it's referencing, while for dropping a table, you must drop the tables starting with the most references to prevent the same invalid values.

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

**Your answer:**
An association table would need a `UNIQUE (col1, col2)` on foreign columns to prevent the same pairs from repeating being added to the table. For example, our checkouts table has `UNIQUE(patron_id, book_id)` because we don't want our data to have repeated data on the same patron checking out the same book. Making each column `UNIQUE` wouldn't solve it because that would only make the columns value unique to that one row and not tied or related to the other column.

---
