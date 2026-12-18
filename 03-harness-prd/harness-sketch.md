# Harness Sketch

Describe Juno's role and task: Juno's role is to act as a personalized documentation agent who can take context from various sources (e.g. meeting notes, transcripts, etc) and generate consistent, high-quality documentation for product managers.

_Rough first pass, Module 3 Lab 1. Not the AI PRD._

## 01 · Context
The agent will be able to see all uploaded context files as well as linked files in the GitHub repo as needed. This in the category of general context files as well as document specific context (e.g. projects, initiatives, features).

## 02 · Tools
The agent can generate documentation such as strategy documents, one pagers, and PRDs given context input and goals from the PM. The agent can also structure the document based on the need and provide recommendations and prioritized actions.

## 03 · Loop
The agent can run as many loops as instructed by the user to refine the content as necessary. When it comes to error scenarios, the agent should run no more than three loops.

## 04 · Memory
The memory should be confined to the specific document that is being produced to prevent any leakage from past documents. Shared context files should be the source of cross pollination between documents as needed.

## 05 · Permissions
The agent can generate documentation based on the information provided to it by the end user. Its permissions fall into three levels:

- **Read:** The agent can read the uploaded context files and linked files in the GitHub repo without asking. It does not change these source files.
- **Draft:** The agent can create and revise draft documents without asking, as part of the refinement loop with the PM.
- **Publish:** The agent can publish a document only after the PM has reviewed the draft and explicitly approved it.

## 06 · Verification
The agent should always check its work while generating the document, but ultimately refinement and verification is the responsibility of the end user to make sure that the produced document is factually correct.
