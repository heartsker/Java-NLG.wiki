
[CRC Cards](https://github.com/heartsker/Java-NLG/files/11023193/crc.pdf)

```json
[
  {
    "name": "Application",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Manages application lifecycle and workflow"
    ],
    "collaborators": [
      "Engine",
      "Dataset"
    ]
  },
  {
    "name": "Engine",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Handles business logic",
      "Manages end-to-end text-generation flow"
    ],
    "collaborators": [
      "Application",
      "Tokenizer",
      "Detokenizer",
      "Generator"
    ]
  },
  {
    "name": "Dataset",
    "superclasses": "RawDataStorage, TokensStorage",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Stores using data"
    ],
    "collaborators": [
      "Generator",
      "Loader"
    ]
  },
  {
    "name": "Loader",
    "superclasses": "",
    "subclasses": "",
    "type": 3,
    "responsibilities": [
      "Loads raw data from file to storage"
    ],
    "collaborators": [
      "Dataset"
    ]
  },
  {
    "name": "Tokenizer",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Translates text into tokenized sequence"
    ],
    "collaborators": [
      "Engine",
      "Dataset"
    ]
  },
  {
    "name": "Preprocessor",
    "superclasses": "",
    "subclasses": "",
    "type": 3,
    "responsibilities": [
      "Prepares loaded raw data for usage"
    ],
    "collaborators": [
      "Dataset"
    ]
  },
  {
    "name": "Detokenizer",
    "superclasses": "",
    "subclasses": "",
    "type": 1,
    "responsibilities": [
      "Translates tokenized sequence into text"
    ],
    "collaborators": [
      "Engine",
      "Dataset"
    ]
  },
  {
    "name": "Generator",
    "superclasses": "",
    "subclasses": "",
    "type": 3,
    "responsibilities": [
      "Generates tokenized sequence"
    ],
    "collaborators": [
      "Engine",
      "Dataset"
    ]
  },
  {
    "name": "RawDataStorage",
    "superclasses": "",
    "subclasses": "",
    "type": 3,
    "responsibilities": [
      "Stores text as raw data"
    ],
    "collaborators": [
      "Dataset"
    ]
  },
  {
    "name": "TokensStorage",
    "superclasses": "",
    "subclasses": "",
    "type": 3,
    "responsibilities": [
      "Stores preprocessed tokenized data"
    ],
    "collaborators": [
      "Dataset"
    ]
  }
]
```