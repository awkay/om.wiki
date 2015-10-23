# **WARNING: THIS DOCUMENT HAS NOT BEEN REVIEWED/APPROVED BY DAVID. IT MAY
CONTAIN INCORRECT OR MISLEADING INFORMATION. THIS DOCUMENT IS BASED ON
OM-1.0-ALPHA4.**

Also, refresh your browser often. I'm pushing very frequent commits to this file
at the moment.

## Introduction

Dynamic queries is a feature whereby you can change the details of the UI query
on the fly. If you've gone through the base introductory tutorials, you've
already seen query parameters. 

The basic idea with dynamic queries is to vary the actual structure or content
of the query, instead of just passing data to your read function parameters.

So, let's set up our tutorial template code, and see if we can do that.

### Setting Up

Please follow the basic setup (to Checkpoint) in the Datascript example (since we use
that as a dependency here). 

### An Example

This is an example where you can look up an entity in a database (which is either
a Person or a TV Show). It detects the entity type, then chooses the correct
renderer. People can have friends, and TV shows can have cast members (which are
people that have real friends).

More to come...the example below works (if I've copy/pasted correctly)

```clj
(ns om-tutorial.core
  (:require [goog.dom :as gdom]
            [goog.object :as gobj]
            [om.next :as om :refer-macros [defui]]
            [om.next.impl.parser :as p]
            [datascript.core :as d]
            [datascript.impl.entity :refer [Entity]]
            [cljs.pprint :refer [pprint]]
            [om.dom :as dom]))

(enable-console-print!)

(def conn (d/create-conn {
                          :person/friends {:db/cardinality :db.cardinality/many}
                          :tvshow/cast    {:db/cardinality :db.cardinality/many}
                          }))

(d/transact conn [
                  {:db/id 1 :person/name "Matt"}
                  {:db/id 2 :person/name "Matthew"}
                  {:db/id 3 :person/name "Jennifer"}
                  {:db/id 4 :person/name "Courtney"}
                  {:db/id 5 :person/name "David"}
                  {:db/id 6 :person/name "Lisa" :person/friends #{2 4}}
                  {:db/id 7 :tvshow/name "Friends (I'll be there for you...)"
:tvshow/cast #{1 2 3 4 5 6}}
                  ])

(declare person)

(defui ListView
       Object
       (render [this]
               (let [list (om/props this)]
                 (dom/ul nil (mapv person list)))))

(def list-view (om/factory ListView))

(defui Person
       static om/Ident
       (ident [this {:keys [db/id]}] [:db/id id])
       static om/IQuery
       (query [this] '[:person/name :db/id {:person/friends [:person/name]}])
       Object
       (render [this]
               (let [{:keys [person/name person/friends]} (om/props this)]
                 (dom/div nil
                          (dom/h2 nil "PERSON " name)
                          (dom/h3 nil "Friends")
                          (list-view friends)
                          )
                 )))

(def person (om/factory Person))

(defui TVShow
       static om/Ident
       (ident [this {:keys [db/id]}] [:db/id id])
       static om/IQuery
       (query [this] [:tvshow/name :db/id {:tvshow/cast (om/get-query Person)}])
       Object
       (render [this]
               (let [{:keys [tvshow/name tvshow/cast]} (om/props this)]
                 (dom/div nil
                          (dom/h2 nil "TV SHOW " name)
                          (dom/h3 nil "Cast members")
                          (list-view cast)
                          )
                 )))

(def tv-show (om/factory TVShow))

(defn to-int [str]
  (if (js/isNaN (js/parseInt str))
    0
    (js/parseInt str)
    ))

(defn entity-type [entity-or-id]
  (let [entity (if (map? entity-or-id) entity-or-id  (d/entity (d/db conn)
entity-or-id))]
    (if (contains? entity :person/name) :person :tv-show)))

(defn query-for [entity-type]
  (case entity-type
    :person (om/get-query Person)
    :tv-show (om/get-query TVShow)
    :none
    ))

(defui ItemViewer
       static om/IQueryParams
       (params [this] {:id 7 :item-query (om/get-query TVShow)})
       static om/IQuery
       (query [this] '[({:item ?item-query} {:db/id ?id})])
       Object
       (getInitialState [this] {:user-input "7"})
       (render [this]
               (let [{:keys [item]} (om/props this)
                     item (first item)
                     state (om/get-state this)
                     user-input (:user-input state)
                     kind (entity-type item)
                     ]
                 (dom/div nil
                          (dom/label #js {:htmlFor "EntityID"} "Entity ID:")
                          (dom/input #js {:value    user-input
                                          :name     "EntityID"
                                          :onChange (fn [evt] (om/set-state!
this {:user-input (.-value (.-target evt))}))})
                          (dom/button #js {:onClick (fn []
                                                      (let [entity-id (to-int user-input)
                                                            kind (entity-type entity-id)]
                                                        (om/set-params! this {:id         entity-id
                                                                              :item-query (query-for kind)
                                                                              })))} "Search!")
                          (dom/div nil
                                   (case kind
                                     :person (person item)
                                     :tv-show (tv-show item)
                                     "No Item Found"
                                     )
                                   )
                          ))
               )
       )

(def item-viewer (om/factory ItemViewer))

(defui RootView
       static om/IQuery
       (query [this] `[{:item/viewer ~(om/get-query ItemViewer)}])
       Object
       (render [this]
               (let [{:keys [item/viewer] :as props} (om/props this)]
                 (item-viewer (first viewer))
                 )))

(defmulti read om/dispatch)

(defmethod read :item-viewer/selected-entity-id [{:keys [state]} key params]
  (d/q '[:find ?v . :where [100 :item-viewer/selected-entity-id ?v]] (d/db conn))
  )

(defmethod read :item/viewer [{:keys [parse selector] :as env} key params] {:value
[(parse env selector)]})
(defmethod read :item [{:keys [state parse selector] :as env} _ params]
  {:value [(d/pull (d/db state) selector (:db/id params))]}
  )
(def app-parser (om/parser {:read read}))
(def reconciler (om/reconciler {:state conn :parser app-parser}))

(om/add-root! reconciler RootView (gdom/getElement "app"))

```
