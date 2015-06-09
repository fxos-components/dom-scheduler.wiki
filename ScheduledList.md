# Scheduled List

The ScheduledList is a virtual list implementation based on the DomScheduler.
It currently lives in `lib/scheduled-list.js`.

The content of the list comes from a `DataSource` that needs to implement the API described 
below. When the content is edited from the list "Edit mode", the list will trigger calls to the source itself.
But there's no observation going on so if the content changes for other reasons the list needs to be made aware of that.

## List API
### Constructor
```javascript
new ScheduledList(container, source, scheduler);
```

#### Container
Here's a container example
```html
    <section>
      <ul>
        <li
          ><h3> </h3
          ><p> </p
          ><div class="overlay"
            ><div class="cursor">↕︎</div></div
          ></li>
      </ul>
    </section>
```
It should contain:
* An `ul` element where the list will be rendered, the `height` of this element will be set to the full height of the list so the container should `overflow:scroll`
* A `template`, which is the DOM node that will be duplicated for every item in the list.

For performance reasons it's important to be mindful of useless `TextNodes` that might be created as part of the template, hence the weird line returns.

### Edit mode
```javascript
list.toggleEditMode()
```
This method returns a promise, fulfilled once the transition is done.

### Notifying of new content insertion
```javascript
list.insertedAtIndex(0);
```
To insert with a nice transition.

```javascript
list.reloadData()
```
For bigger, instantaneous changes.

### Scrolling
```javascript
list.scrollTop
```
Will give you the *cached* scroll top position (not causing a reflow).

```javascript
list.scrollInstantly(by)
```
Will do as it says.

```javascript
list.updateListHeight()
```
Can be called if the number of items in the list has changed, it'll return a scheduler promise fulfilled after the mutation is executed. This will also cause the scrollbar to flash.

## Data Source API
### Filling up the list items
```javascript
populateItem: function(item, i)
```
* `item` is a DOM node formatted like the template
* `i` is the index of the record

#### What if the content is not ready? (async fetch...)
`populateItem` should return a `boolean` indicating if the item was indeed populated or not.
If not, the list will toggle a "placeholder" class on the item and call `populateItem` again once the scrolling slows down if the item is still part of the viewport.

This should enable the data source to work with a shallow array of content with the correct size, then populate/cleanup the array as the list is scrolled.
eg.
* Loading 250 items at first
* Them loading 250 more once it was asked to populate item 125
* and so on...

TBD: we might want to give the data source more information about the viewport window.

### Accessing raw content
```
getRecortAd: function(i)
```
Returns the raw data for this item.

### Geometry
```javascript
indexAtPosition: function(pos)
```
Should return the record index that needs to be displayed at the `pos` position.

```javascript
positionForIndex: function()
```
The oposite :)

```javascript
fullLength: function()
```
The total number of items in the list.

```javascript
itemHeight: function()
```
The height of an item in the list, in pixels. Should match the height of the template.

```javascript
fullHeight: function()
```
The total height of the list in pixels.

### Edition support
```javascript
insertAtIndex: function(index, record)

replaceAtIndex: function(index, record)

removeAtIndex: function(index)
```
