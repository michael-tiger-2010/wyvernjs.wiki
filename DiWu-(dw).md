DOM utility library simplifying element manipulation, events, animations, and styling. Exported as `dw` or `diwu`.  

**Note:** This does pollute `prototype`, but safely. There is a check to not override existing/other imported properties. See below for details on how to disable/force these extensions.

---

#### 👟 **Methods**  

1. **`on(eventType: string | string[], listener: Function, options?: Object): Element`**  
   Attaches event listener(s) to an element. Handles multiple events via array.  
   ```js
   el.on('click', handleClick);
   el.on(['mouseenter', 'mouseleave'], handleHover);
   ```

2. **`once(eventType: string, listener: Function, options?: Object): Element`**  
   Attaches a one-time event listener. Automatically removes itself after execution.  
   ```js
   el.once('load', initComponent);
   ```

3. **`promiseMeOnce(eventType: string, listener?: Function, options?: Object): Promise`**  
   Same as once, but returns a promise that resolves on the event.
   ```js
   console.log('click the button!');
   await button1.promiseMeOnce('click')
   console.log('you win!')
   ```

4. **`off(eventType?: string | string[] | '*', listener?: Function): Element`**  
   Removes event listener(s). Use `'*'` to remove all listeners.  
   ```js
   el.off('click', handleClick); // Remove specific listener
   el.off('click', '*');         // Remove all listeners for 'click'
   el.off('*');                  // Remove all listeners
   ```

5. **`animateTo(animation: Object | Object[], duration: number, easing?: string, iterations?: number): Element`**  
   Applies CSS animation. Applies final state post-animation.  
   ```js
   el.animateTo({ opacity: 0 }, 500, 'ease-in');
   ```

6. **`addChildren(children: Element[]): Element`**  
   Appends multiple child elements.  
   ```js
   el.addChildren([child1, child2]);
   ```

7. **`appendTo(parent: Element): Element`**  
   Appends the element to a parent.  
   ```js
   newEl.appendTo(document.body);
   ```

8. **`prependTo(parent: Element): Element`**  
   Prepends the element to a parent.  
   ```js
   newEl.prependTo(parent);
   ```

9. **`replaceAs(newElement: Element): Element`**  
   Replaces the element with `newElement`. Returns `newElement`.  
   ```js
   const newEl = oldEl.replaceAs(createElement('div'));
   ```

10. **`empty(): Element`**  
   Clears all child nodes.  
   ```js
   el.empty();
   ```

11. **`prepend(node: string | Element | Element[]): Element`**  
    Inserts content at the start of the element.  
    ```js
    el.prepend('Header');
    el.prepend([child1, child2]);
    ```

12. **`append(node: string | Element | Element[]): Element`**  
    Appends content to the element.  
    ```js
    el.append('Footer');
    el.append([child1, child2]);
    ```

13. **`text(content: string): Element`**  
    Sets text content.  
    ```js
    el.text('Hello World');
    ```

14. **`html(content: string): Element`**  
    Sets inner HTML.  
    ```js
    el.html('<div>Content</div>');
    ```

15. **`setAttrs(attrs: Object | string, value?: string): Element`**  
    Sets attributes. Accepts an object or key/value pair.  
    ```js
    el.setAttrs({ id: 'box', 'data-info': '42' });
    el.setAttrs('id', 'box');
    ```

16. **`setClasses(classes: string | string[]): Element`**  
    Adds class(es).  
    ```js
    el.setClasses('active');
    el.setClasses(['active', 'highlighted']);
    ```

17. **`removeClasses(classes: string | string[]): Element`**  
    Removes class(es).  
    ```js
    el.removeClasses('disabled');
    ```

18. **`css(styles: Object): Element`**  
    Applies inline styles.  
    ```js
    el.css({ color: 'red', fontSize: '20px' });
    ```

19. **`thendo(callback: Function): Element`**  
    Triggers callback after CSS transitions/animations/media events.  
    ```js
    el.animateTo({ opacity: 0 }).thendo(() => el.hide());
    ```

20. **`hide(): Element`**  
    Hides element (stores original `display` value as `data-originalDisplay`).  
    ```js
    el.hide();
    ```

21. **`show(displayType?: string): Element`**  
    Shows element. Uses given display if supplied, else original `display` or falls back to `'block'`.  
    ```js
    el.show('flex');
    ```

22. **`toggle(displayType?: string): Element`**  
    Toggles visibility.  
    ```js
    el.toggle();
    ```

23. **`wait(ms: number): Promise`**  
    Waits in a promise chain. 
    ```
    fetch('/api/json').wait(300).then()
    ```

---

#### 👓 **Properties**  

1. **`siblings: Element[]`**  
   Returns sibling elements, excluding itself. (similar to `.children` on the parent)  
   ```js
   const siblings = el.siblings;
   ```

2. **`classes: Proxy`**  
   Proxy for class manipulation. Returns `true`/`false` for class presence.  
   ```js
   el.classes.active = true;       // Adds class "active"
   el.classes.highlighted = false; // Removes class "highlighted"
   ```

3. **`attrs: Proxy`**  
   Proxy for attribute manipulation.  
   ```js
   el.attrs.id = 'box';       // Sets attribute
   const id = el.attrs.id;    // Gets attribute
   delete el.attrs['data-x']; // Removes attribute
   ```

---

#### 🔎 **Query Methods**  
Available on `Element`, `Document`, and `DocumentFragment`.  

1. **`qs(selector: string): Element | null`**  
   Alias for `querySelector`.  
   ```js
   const child = el.qs('.item');
   ```

2. **`qsa(selector: string): NodeList`**  
   Alias for `querySelectorAll`.  
   ```js
   const items = el.qsa('.item');
   ```

3. **`$(id: string): Element | null`**  
   Alias for `getElementById`.  
   ```js
   const box = el.$('container');
   ```

---

#### 🚩 **Initialization**  
```js
dw.init(params?: Object)
```
- Optionally pass `{ methodName: false }` to skip extending a method.  
- Use `{ methodName: 'force' }` to override existing methods.  
```js
// Skip adding 'on' and force-add 'css'
dw.init({ on: false, css: 'force' });
```