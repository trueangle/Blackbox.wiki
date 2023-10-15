### Motivation 
The primary objective of the framework is to ensure scalability of the project, providing high reusability of code hierarchies by decoupling them from each other. This can be especially beneficial for a large projects to support parallel development by different teams. 
For small projects or MVP’s, the framework provides tools, facilitating rapid development by enabling such projects to be scale-ready right from the start.

### At a high level
This is achieved by breaking the application logic up into separate independent parts called black-boxes. Each black-box has a simple and strictly defined interface that hides the implementation from external context. Each black-box can be seen as a sub-application that may be used separately from the context of the app.

The hierarchy of black boxes forms a tree-like structure of the entire application, where each black box performs a specific task influencing the application's state at a specific moment in time. 

To maintain reusability the following rule must be followed: the parent black box is aware its children black-boxes, whereas child black-boxes know nothing about the parent and the outer context. Hierarchy example:

[[https://github.com/trueangle/Blackbox/blob/master/wiki/img/black_box_high_level_tree.png|alt=Blackbox Kotlin multiplatform framework documentation high level tree]]

Any UI element can be represented as a black-box: views, screens, or a collection of screens organised into a navigation flow. These elements are defined declaratively as [@Composable](https://developer.android.com/jetpack/compose/mental-model) functions with the following interface:

`💡 Blackbox : F(config, dependencies, io) → Composable`

Such black-box functions grouped within a particular domain forms a **Feature** that conforms to the principles of a Blackbox. This Feature follows the same guidelines for configuration, dependencies, and input/output interfaces but offers more intricate results. Think of a Feature as an abstract black-box, which can be visualized as a factory class or a collection of factory methods. It produces diverse outputs depending on the Feature's API. A Feature can encompass a single screen or involve multiple configured flows that are provided based on specific use-cases.

[[https://github.com/trueangle/Blackbox/blob/master/wiki/img/black_box_mid_level_tree.png|alt=Blackbox Kotlin multiplatform framework documentation mid level tree]]


In addition to visual elements, every black-box function may have business **Logic** and **State** that is mapped to these elements. Since black-box [@Composable](https://developer.android.com/jetpack/compose/mental-model) can be called multiple times during function recomposition, it is essential to have a mechanism for keeping business logic and state from being recreated at every recomposition. 

To address this, each function has its own **Scope** tied to its lifecycle. The **Scope** is created during function init and lives as longer as function is active surviving system configuration changes (mostly applicable for Android). **Scope** decouples the **Logic** from the user interface and serves as the appropriate place to define DI graph of a particular function.

When the black-box is no longer active (in more technical, [@Composable](https://developer.android.com/jetpack/compose/mental-model) leaves the composition), **Scope** gets automatically cleared along with all the objects defined in it, resulting in proper memory management.

[[https://github.com/trueangle/Blackbox/blob/master/wiki/img/black_box_low_level_tree.png|alt=Blackbox Kotlin multiplatform framework documentation low level tree]]

## Component glossary.

1. **View.** An abstract user interface component, that may represent a screen or a part of it.
2. **Scope.** Lifecycle aware container that is used for creating, keeping and disposing black-box function DI graph. 
3. **Config.** A set of parameters or arguments that are used to configure the black-box during initialisation.
4. **Dependencies.** A set of external dependencies that are used by black-box function to operate. 
5. **IO.** Reactive Input/Output used for exchanging events between black-boxes.
6. **NavigationFlow**: A component used to describe declarative navigation between black boxes.
7. **Coordinator.** A component that encapsulates navigation logic by taking navigation details out of black-box functions, making them context-independent.