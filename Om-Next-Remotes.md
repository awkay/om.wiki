# **WARNING: THIS DOCUMENT HAS NOT BEEN REVIEWED/APPROVED BY DAVID. IT MAY
CONTAIN INCORRECT OR MISLEADING INFORMATION. THIS DOCUMENT IS BASED ON
OM-1.0-ALPHA.**

## Introduction

This is a continuation of the [Om Next Overview](https://www.github.com/omcljs/om/wiki), concentrating on how
remote interactions work. 

## Important Concepts

You must understand all of the stuff discussed in the query and mutation parts
of the overview. Reading the overview docs of Relay is also recommended.

## Remotes

Om Next gives a homogenous picture for both the server and client-side.
Everything you leared about parsing and mutation is identical when it comes to
the server-side story: Query fragments can be sent to the server to be satisfied
instead of grabbing the data in app-local state. Thus, you client-side picture
is really more like this (loving the ASCII graphics):

```
       app-local state
       +-------------------+                               +----------------------+
       | UI-related data   |                               |                      |
       |                   |                               | Parsing, reading,    |
       |                   |<-------- network comms ------>| mutation             |
       | Data (cached)     |    (query and results)        |                      |
       | from a server     |                               |                      |
       +-------------------+                               +----------------------+
```

So the first thing to realize is that you can use the same skills you acquired 
on the client side to write the query and mutation handling on the server. If you're
lucky enough to have a Datomic back-end then passing query fragments straight to your
database is trivial (adding in security, of course).

This should start to clear up what you are doing with mutations as well. If a 
mutation goes to the server, and includes (follow-up) reads, then the
server can fufill all of those requests in a single round-trip.

A mutation on the client indicates remote interaction via something
similar (WARNING API CHANGING):

```clj
(defmethod mutate 'change-something
  [{:keys [state ref]} _ new-props]
  {:remote :serverA
   :action ;; OPTIMISTIC UPDATE
   (fn []
     ...immediate local app-state changed...
   })
```

where the mutation does two things: immediate application of state change, 
and queues up the remote.

Remember that your API call to the mutate also includes remotes. This allows
the network request to include the reads necessary to make sure the final
app state cache is up-to-date.


### Instructing Om Next to use a remote

**WARNING:** API IN FLUX. TREAT AS CONCEPTUAL!!!!

Using a remote is as simple as adding more keys to the response of your client
read:

```clj
(defn read :datakey [e k p] { 
     :value   current-cached-result-data
     :serverA query-fragment
     :serverB query-fragment
     ... })
```

when the parser see this, it will return (in this line of evaluation) any
`:value` that you've returned, and also forward the specified query fragments to
your communication code.

### Communication code

Communication is up to you. The hook up (seems to be in flux): give a map to the
reconciler when you create it that names the various remotes as keys, and
provides a function to be called to handle the communication.

```clj
(def reconciler
  (om/reconciler
    {:state     app-state
     :parser    my-parser
     :send      { 
                 :serverA (fn [args] ...)
                 :serverB (fn [args] ...)
                }
    }))
```

Now when your read indicates that portions of the data come from different
places you can have this turn into the appropriate queries needed to
compose data from disparate sources into your final app state.

Of course, you have to manage all of the specifics of the app state itself.


