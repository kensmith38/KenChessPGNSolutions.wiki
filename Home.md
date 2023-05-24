# KenChessPGNSolutions
**Two objectives:**
1. Tutorial for designing a PGN Chess Player
2. Library for myself for a future planned project, "Ken Chess Trainer".

**Clarify what this doesn't do!**
1. It does not play a game against the computer.
2. Currently, it does not allow you to create a PGN game.
## Current  Functionality
- **Tutorial** Provides a good tutorial for creating a C# application (with a GUI chess board) to navigate through a PGN game.
- **Reusable Components** There are several useful utility classes:
    - UtilitiesLegalUCIMoves: get all legal moves for active player
    - UtilitiesConvertPgnSANtoUCI: convert moves to Universal Chess Interface notation
    - StructuredPGNGame: Powerful C# Class object easily created from raw PGN ASCII multi-game text (and a specific game number).
- **Shown below are the first two pages of the Design Tutorial**
## Tutorial Page 1
![DesignTutorial01Prerequisites](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/9c46e507-3b37-40cd-850c-002949526c98)
<!--
## Tutorial Page 2
![DesignTutorial02Objective](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/1a8d284c-a5e1-4b8a-bd31-fea2408ff4a4)
## Tutorial Page 3
![DesignTutorial03Phase1](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/239f34fa-fe6f-4a1a-ae86-d2ff93075403)
## Tutorial Page 4
![DesignTutorial04RawPgnTokenizer](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/0b5f4e8e-1232-4db9-b08e-a0da2c1e5013)
## Tutorial Page 5
![DesignTutorial05RawPgnTokenizerCode](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/f94f5e38-6952-41bb-8d79-010097b21b86)
## Tutorial Page 6
![DesignTutorial06ExtractGameTags](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/3d0b0aba-3510-4d29-ba1b-5cef670cebfe)
## Tutorial Page 7
![DesignTutorial07CreateListBlobs](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/027d850f-c2ac-4025-97a2-630bc520cf6c)
## Tutorial Page 8
![DesignTutorial08ParseBlobsIntoNodes](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/6a2c20f4-c936-4ad2-af35-ef83bad060b4)
## Tutorial Page 9
![DesignTutorial09ExplainFindingParentNode](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/3c8d700d-d10e-4d1c-be31-cc399a8f0692)
## Tutorial Page 10
![DesignTutorial10SetRemainingPropertiesForNodes](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/357b69d2-45fd-488b-8932-0d9720927ca6)
## Tutorial Page 11
![DesignTutorial11Phase2](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/6a178886-8a91-413d-8498-f0c11c000b17)
## Tutorial Page 12
![DesignTutorial12GUIChessBoard](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/05809ff4-bf17-461f-914d-839e30ea10cb)
## Tutorial Page 13
![DesignTutorial13RichTextDetails1](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/887d010b-f47b-4def-90e3-f1726af5a12c)
## Tutorial Page 14
![DesignTutorial14RichTextDetails2](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/007f2633-8ef9-4ab5-9c3a-c9bf6e96483c)
## Tutorial Page 15
![DesignTutorial15AlgorithmSANtoUCI](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/1a9962e2-d081-4bca-b501-08be4877801a)
## Tutorial Page 16
![DesignTutorial16AlgorithmSANtoUCIfor RNBQK](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/2e5d1d5e-1159-4d6d-8f60-0e541255055c)
## Tutorial Page 17
![DesignTutorial17AlgorithmSANtoUCIWhenDisambiguation](https://github.com/kensmith38/KenChessPGNSolutions/assets/65506076/59fcd826-f9dd-4d6a-bdba-a6d1b2d01cc1)
-->