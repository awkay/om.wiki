# **WARNING: THIS DOCUMENT HAS NOT BEEN REVIEWED/APPROVED BY DAVID. IT MAY
CONTAIN INCORRECT OR MISLEADING INFORMATION. THIS DOCUMENT IS BASED ON
OM-1.0-ALPHA3.**

Also, refresh your browser often. I'm pushing very frequent commits to this file
at the moment.

## WARNING NUMBER 2

This document intends to cover the basics of Om Next dynamic queries, which may
not even exist yet. At the very least the API is incomplete and evolving, and I
do not claim to be able to read David's mind. I'm even, at the moment, assuming
I know what the term "dynamic queries" means.

I'm probably talking out of my rear-end in the document.

Feel free to correct me. I'm mainly talking myself through
the code.

## Introduction

Dynamic queries seems to be a feature whereby you can change
the details of the UI query on the fly. If you've gone through
the base introductory tutorials, you've already seen query 
parameters. 

I think the basic idea with dynamic queries is to vary
the actual structure of the query, instead of just passing
data to your read function parameters.

So, let's set up our tutorial template code, and see if we
can do that.

### Setting Up

Please follow the basic setup (to Checkpoint) in [[Quick Start (om.next)]].

### An Example

