# Text Matcher Service

## Overview

Text Matcher is a Java Spring Boot application designed to calculate the similarity between a reference file (File A) and a set of other text files in a specified directory. The similarity is calculated using a word-based intersection approach (Jaccard Index) to measure text similarity accurately.

## Core Components

### MatchResult

A class representing the similarity result, containing the file name and similarity percentage.

### TextMatchService

Interface defining the contract for similarity calculation.

### TextMatchServiceImpl

Service implementation that reads files and calculates similarity.

### MatchController

REST controller exposing two endpoints:

- /api/match/all: Returns all similarity results

- /api/match/best: Returns the best match result

## How to Use

### 1. Set up the environment

- Ensure Java 17 or higher is installed

- Install Maven to build and manage dependencies

### 2. Configure properties

Create an application.properties file inside src/main/resources and add:

```properties

fileA.path=src/main/resources/static/fileA.txt

pool.dir=src/main/resources/static/pool

```

Configuration Details:

- fileA.path: Path to the reference file

- pool.dir: Path to the folder containing files to compare

### 3. Run the application

From the project directory, run:

```bash

mvn spring-boot:run

```

Access the endpoints via:

- http://localhost:8080/api/match/all

- http://localhost:8080/api/match/best

## Example Response

### /api/match/all

```json

[

    {

        "fileName": "file1.txt",

        "similarity": 100.0

    },

    {

        "fileName": "file3.txt",

        "similarity": 54.166666666666664

    },

    {

        "fileName": "file2.txt",

        "similarity": 8.333333333333332

    },

    {

        "fileName": "file4.txt",

        "similarity": 0.0

    }

]

```

### /api/match/best

```json

{

    "fileName": "file1.txt",

    "similarity": 100.0

}

```

## Technical Notes

- The application uses Jaccard Index to measure the similarity between two sets of words

- Built using Spring Boot for REST APIs

- Files are loaded using Spring's PathMatchingResourcePatternResolver

## Algorithm Details

The Jaccard Index is calculated using the following formula:

```

Similarity = |A ∩ B| / |A ∪ B| × 100

```

Where:

- A = Set of words in the reference file

- B = Set of words in the comparison file

- |A ∩ B| = Number of common words

- |A ∪ B| = Total number of unique words in both files

## Project Structure

```

src/

├── main/

│   ├── java/

│   │   └── com/example/textmatcher/

│   │       ├── controller/

│   │       │   └── MatchController.java

│   │       ├── service/

│   │       │   ├── TextMatchService.java

│   │       │   └── TextMatchServiceImpl.java

│   │       └── model/

│   │           └── MatchResult.java

│   └── resources/

│       ├── application.properties

│       └── files/

│           ├── fileA.txt

│           └── pool/

│               ├── file1.txt

│               ├── file2.txt

│               ├── file3.txt

│               └── file4.txt

```

## Requirements

- Java 17 or higher

- Maven 3.6 or higher

- Spring Boot 2.7 or higher

## License

This project is licensed under [License Name Here] – see LICENSE.md for details.
