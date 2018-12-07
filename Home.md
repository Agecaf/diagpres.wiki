# Introduction

Diagpres is a tool for writing down proofs which are hard to follow with text alone, and which benefit from having a diagram being constructed along with the proof. Examples of such are "diagram chases" and arguments using spectral sequences.

In particular, Diagpres presents a diagram together with text and math; hiding, showing and emphasizing parts of the diagram as people follow the proof.

The purpose of this wiki is to provide a guide on how to use diagpres.

# Overview

These are the steps to using diagpres;

## 1) Draw the diagram

The diagram is a svg file that can be made in Inkscape. [Essentials of Inkscape for Diagpres] [Other useful Inkscape tips]

Elements of the diagram can be given identifiers so that they can be selected and altered during the proof. [Regex and choosing the right identifiers]

## 2) Write the proof

The data of the proof is written in a YAML file. [Format of the data YAML file] [Essentials of YAML]

The text of the proof is written in HTML with MathJax. [Essentials of HTML and MathJax]

For each step of the proof, you can select parts of the diagram and apply filters to them. [Using filters]

There will be several templates and examples available of the data YAML file.

## 3) Embed into a webpage

Finally, the proof has to be placed into a website. [Embedding into a website]

There will be templates.