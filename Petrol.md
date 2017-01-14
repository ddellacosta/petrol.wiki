Petrol is a simple event handling library using core.async which focuses on using core Clojure features and functional programming fundamentals to promote easily maintainable, flexible and robust ClojureScript-based client-side web applications.

It is meant to be used with a simple React-based rendering library like [Reagent](https://github.com/reagent-project/reagent) (or [Rum](https://github.com/tonsky/rum) or [Quiescent](https://github.com/levand/quiescent) ?), and the [examples](https://github.com/krisajenkins/petrol/tree/master/examples) provided use reagent.

### Application Structure

Petrol assumes a structure using components following a consistent pattern:

```clojure
(defn user
  [ui-chan {:keys [first-name last-name]}]
  [:div.user
    [:span.first-name (str "First name: " first-name)]
    [:span.last-name (str "First name: " first-name)]])

(defn users
  [ui-chan {:keys [users] :as app}]
  [:div.users
  (map (partial user ui-chan) users)]
```

At the root these are connected to the React lifecycle via the render function:

```clojure
...
  (:require [petrol.core :as petrol]
            [reagent.core :as reagent]
             ...
             ))

(defn root
  [ui-channel app]
  [:div.app
    [:h2 "User List" (users ui-channel app)]])

(defn render-fn
  [ui-channel app]
  (reagent/render-component [root ui-channel app]
                            js/document.body))```

To initialize and load app state into the render tree, you set an app state atom with inital state, and pass in the app state atom and your render function.

```clojure
(def initial-state
  {:users [{:first-name "George" :last-name "Milton"}
           {:first-name "Lennie" :last-name "Small"}]})

(defonce !app
  (reagent/atom initial-state))

(defn ^:export main
  []
  ...
  (petrol/start-message-loop! !app render-fn))
```

While in this case we are using Reagent to render, and thus pass in a Reagent `ratom`, a standard ClojureScript atom will suffice.

### Event Handling