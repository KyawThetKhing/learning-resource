# Angular Directives: A Comprehensive Guide

This document provides a detailed overview of Angular directives, their types, and how to create and use them effectively.

## 1. Overview

In Angular, **directives** are classes that add new behavior to elements in the template. They allow you to attach custom behaviors to elements in the DOM, making them a powerful tool for creating reusable and dynamic components.

Directives are a core concept in Angular and are used to manipulate the DOM, manage focus, and respond to user events.

## 2. Types of Directives

There are three main types of directives in Angular:

### Component Directives

Components are a special type of directive that comes with a template. They are the main building blocks of an Angular application, used to create UI widgets with their own view and logic.

- **Decorator**: `@Component`
- **Purpose**: To create UI components with a template, styles, and logic.
- **Example**:
  ```typescript
  import { Component } from '@angular/core';

  @Component({
    selector: 'app-custom-component',
    template: '<h1>Hello, {{ name }}!</h1>',
  })
  export class CustomComponent {
    name = 'Angular';
  }
  ```

### Structural Directives

Structural directives are responsible for shaping or reshaping the DOM's structure, typically by adding, removing, or manipulating elements. They are easily recognizable by the asterisk (`*`) prefix.

- **Common Examples**: `*ngIf`, `*ngFor`, `ngSwitch`
- **Purpose**: To conditionally render or loop over elements.
- **Example**:
  ```html
  <div *ngIf="isLoggedIn">Welcome, User!</div>

  <ul>
    <li *ngFor="let item of items">{{ item }}</li>
  </ul>
  ```

### Attribute Directives

Attribute directives change the appearance or behavior of an element, component, or another directive. They are used as attributes on elements.

- **Common Examples**: `[ngClass]`, `[ngStyle]`
- **Purpose**: To modify the properties of an element.
- **Example**:
  ```html
  <p [ngStyle]="{ color: 'blue' }">This text is styled with ngStyle.</p>

  <div [ngClass]="{ 'highlight': isHighlighted }">This div is conditionally highlighted.</div>
  ```

## 3. Custom Directives

You can create your own custom directives to encapsulate reusable behavior.

### Creating a Custom Directive

Use the `@Directive` decorator to create a custom directive.

- **Decorator**: `@Directive`
- **Selector**: A CSS selector that identifies the elements the directive should be applied to.

### Using `Renderer2`, `ElementRef`, `HostBinding`, and `HostListener`

- **`ElementRef`**: Provides direct access to the host DOM element. **Use with caution** as it can make your application vulnerable to XSS attacks.
- **`Renderer2`**: A safer way to manipulate the DOM. It provides an abstraction layer that helps protect against XSS vulnerabilities.
- **`HostListener`**: Decorator that declares a DOM event to listen for, and provides a handler method to run when that event occurs.
- **`HostBinding`**: Decorator that marks a DOM property as a host-binding property and supplies configuration metadata.

### Best Practices and Caveats

- **Avoid Direct DOM Access**: Prefer `Renderer2` over `ElementRef` for DOM manipulation.
- **Keep Directives Focused**: A directive should have a single, well-defined purpose.
- **Reusable**: Design directives to be reusable across different components.

## 4. Directive Usage Examples

### Custom Attribute Directive Example

A directive that highlights an element when the mouse enters it.

```typescript
import { Directive, ElementRef, HostListener, Renderer2 } from '@angular/core';

@Directive({
  selector: '[appHighlight]'
})
export class HighlightDirective {
  constructor(private el: ElementRef, private renderer: Renderer2) {}

  @HostListener('mouseenter') onMouseEnter() {
    this.renderer.setStyle(this.el.nativeElement, 'background-color', 'cyan');
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.renderer.removeStyle(this.el.nativeElement, 'background-color');
  }
}
```
**Usage:**
```html
<p appHighlight>Hover over me to see the highlight effect.</p>
```

### Custom Structural Directive Example

A directive that conditionally renders an element after a delay.

```typescript
import { Directive, Input, TemplateRef, ViewContainerRef } from '@angular/core';

@Directive({
  selector: '[appDelay]'
})
export class DelayDirective {
  constructor(
    private templateRef: TemplateRef<any>,
    private viewContainer: ViewContainerRef
  ) {}

  @Input() set appDelay(time: number) {
    setTimeout(() => {
      this.viewContainer.createEmbeddedView(this.templateRef);
    }, time);
  }
}
```
**Usage:**
```html
<div *appDelay="1000">This content will appear after 1 second.</div>
```

## 5. Lifecycle in Directives

Directives can implement the same lifecycle hooks as components, except for the view-related hooks (`ngAfterViewInit`, etc.), unless the directive is a component.

- **`ngOnInit()`**: Called once, after the first `ngOnChanges()`.
- **`ngOnChanges()`**: Called before `ngOnInit()` and whenever one or more data-bound input properties change.
- **`ngOnDestroy()`**: Called just before the directive is destroyed.

## 6. Common Directive-related APIs

- **`Renderer2`**: For safe DOM manipulation.
- **`ElementRef`**: For direct access to the host element (use with caution).
- **`HostListener`**: To listen for DOM events on the host element.
- **`HostBinding`**: To bind properties on the host element.
- **`TemplateRef`**: Represents an embedded template that can be used to instantiate embedded views.
- **`ViewContainerRef`**: Represents a container where one or more views can be attached.

## 7. Best Practices

- **Avoid Direct DOM Manipulation**: Use `Renderer2` for better security and to decouple your application from the rendering layer.
- **Prefer `Renderer2`**: It's the recommended way to interact with the DOM.
- **Keep Directives Focused and Reusable**: Create directives that perform a specific task and can be reused.
- **Use Structural Directives Carefully**: Be mindful of performance when creating complex DOM structures with structural directives.

## 8. Summary

Directives are a fundamental part of Angular, enabling developers to extend HTML with new syntax and behavior. By understanding the different types of directives and how to create custom ones, you can build more dynamic, reusable, and maintainable Angular applications. They are essential for encapsulating behavior and interacting with the DOM in a safe and efficient manner.
