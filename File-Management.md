Here we describe the file naming and organisation standards used by Kim Plummer's research group.
The bottom line of this document is to address the following concerns:

- If you don't know what a file is, you can't use it
- If no one else knows what your data are, they can't use them
- If your data are not organised well, they will probably get lost

The solution is to treat your data exactly as if they were a biological sample.
These guidelines demonstrate how you and other members of the Plummer research group can:

- Label data well
- Know where data is kept
- Keep data safe

The benefits of this standard relies on everyone **adhering to them**, so please do.

This documents is based on the [recommendations provided by Andrew Robinson](https://docs.google.com/document/d/1MnySbZtWXX8jksXaM9xN7BvWutOAzJj5TwLkvW2rhu8/edit#heading=h.1xvh5ecivqmj) in April 2015.

## File storage

The primary file storage service is the La Trobe [research data storage](http://www.latrobe.edu.au/eresearch/services/storage) \(rdfs\) system.
For instructions on connecting to the rdfs drive see the 'Connecting to the Plummer drive' protocol.


## Projects

For the purpose of this document we use project in the IT sense which roughly translates to 'experiment' in biologist speak.
An example of a project in this context might be annotating a genome, sequencing a genome, a differential transcriptomics analysis, or cloning a gene.
The result of one project can become the foundation of another project (e.g. a more detailed analysis of a differentially transcribed gene).
Essentially, data are stored as a series of results from numerous projects.

All project specific data lives in the `Projects` folder.
Each project goes in its own folder with the project start-date (in reverse) followed by a dash and then a short title.
For example `2015-04-27-AvrRvi5_cloning` would be a good project folder name.
Note that the start-date is arbitrary, it is simply meant to keep the folders ordered chronologically and to avoid naming conflicts (there are only so many short titles).
If you don't remember the start-date, simply use todays date, it isn't too important.


### The project `README`

Every project should contain a `README.txt` file to describe the project in general.

We use plain text description files so that everyone can read the files regardless of their operating system, available software or method of access (you can't really read a word document via a terminal connection to a server).
If you are looking for a simple way to introduce some basic formatting to the document to make things clearer I suggest looking at the [markdown syntax](https://help.github.com/articles/markdown-basics/).
Note that it is inteded for conversion to HTML but it is still easily read as plain text.

Things to include might be:

- Any long title that you want to use for the project
- An overview of the project
  - What are you trying to do?
  - What kind of data will you end up with?
- The organism(s) used during the project
  - Where are they from?
  - Isolate numbers
  - # of generations from passage (where relevant)
- The originating data used
  - Where is it from
  - Permissions or restrictions associated with it
- Other material associate with this project
  - Papers
  - Presentations
  - Theses
  - Lab books
  - Submissions to public databases 
- Permissions associates with the results.
  That is, are we free to share this information with collaborators or the public?

### Directory structure
The structure of the projects directory depends on the complexity of the project.
For a simple project, you might only need to have 1 subfolder to contain your results.

```
2015-04-27-example_project
├── README.txt
└── step-01-growth_rate_invitro
    ├── vivp_growth_rate_in_vitro.csv
    └── vivp_growth_rate_in_vitro.csv.txt
```

 

Project folders have a standard structure as shown below.
```
2015-04-27-ExampleProject
├── data
│   ├── my_genome.fasta
│   └── my_genome.fasta.txt
├── README.txt
├── step01
│   ├── atg123_primers.fasta
│   └── atg123_primers.fasta.txt
├── step02
│   ├── atg123_gel_image.jpeg
│   └── atg123_gel_image.jpeg.txt
└── step03
    ├── atg123_sequenced.abi
    ├── atg123_sequenced.abi.txt
    ├── atg123_sequenced.fasta
    └── atg123_sequenced.fasta.txt
```

This sample project involves a PCR amplification followed by sanger sequencing.
In the base folder we have a `README.txt` file which briefly describes the project, what the organisms are, and where you can find out more (papers, theses, lab books etc).

In the `data` folder there is the result of a previous project (a genome), and another file with `.txt` appended to it.
`my_genome.fasta.txt` describes what my_genome.fasta is and where it has come from (which project, which collaborator, which website).
These `*.txt` files are used in the same way throughout the project to describe data and results.
They are named like this so that it is easy to tell which file they refer to.

In `step01` we have the results of step 1. 
We have designed some primers to amplify atg123.
in `step01/atg123_primers.fasta.txt` we describe how we designed the primers (maybe you used some software, or you want to note the T<sub>M</sub> of the pairs.
In this folder you might also have raw output from PRIMER3 or possible primer dimers each labelled with their own `*.txt` file.

In `step02` we have amplified atg123 and visualised it in a gel.
Gel images count as data, so include it and add a `*.txt` file.

Finally, in `step03` we have sent off the PCR product for sanger sequencing and have included the returned results.

Hopefully this makes sense to people.


## File naming guidelines

Avoid using spaces in filenames, use `underscores_to_indicate_spaces` or use `CamelCaseToSeparateWords`.


## File formats

Data should be stored as [plain text files](http://en.wikipedia.org/wiki/Plain_text) wherever possible.
Rather than saving your tables as an excel spreadsheet, save it as a [comma-separated values (CSV)](http://en.wikipedia.org/wiki/Comma-separated_values) (or similar) file.
Microsoft word (.docx or .doc) is never an acceptable data storage format.

Use [UTF-8](http://en.wikipedia.org/wiki/UTF-8) text encoding for all of your plain text documents when you have a choice.
This is the current standard encoding in computing and will guarantee that everyone can read the file.
For most applications this will be the default encoding, but some programs (like excel) _might_ save to CSV using an older format such as [ASCII](http://en.wikipedia.org/wiki/ASCII).
Likewise, if you try to view a CSV file in excel and it looks like gibberish, make sure that you set the encoding to UTF8 when reading the file.

Obviously, for things like BAM files you don't necessarily need to convert them to the plain text equivalent format (SAM) for storage.


## Finally

This is still a messy draft.
Please feel free to change what you like.