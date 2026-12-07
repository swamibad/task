Building Your First App and Troubleshooting Common Issues
1. Introduction
React Native is an open-source framework developed by Meta. It is used to develop mobile applications for Android and iOS using JavaScript or TypeScript.

React Native allows us to use a common codebase for both platforms.

Advantages:
- Cross-platform development
- Code reusability
- Fast Refresh
- Easy UI development using components
- Reduces development time
2. Requirements for React Native Development
Before creating a React Native application, we need to install the following software:
- Node.js – To run JavaScript and development tools
- npm – To install packages and dependencies
- JDK – Required for Android application development
- Android Studio – Provides Android SDK and emulator
- VS Code – To write and edit code
- React Native CLI – To create and run React Native projects
3. Creating Your First React Native App
Step 1: Open the terminal.
Step 2: Create a new React Native project
Step 3: Navigate to the project folder
Step 4: Open the project in VS Code.
Step 5: Start the Android emulator using Android Studio
Step 6: Run the React Native application
npx.cmd react-native run-android

React Native File Structure
React Native file structure is the arrangement of files and folders in a React Native project. Each file has a specific purpose.

Important folders and files:
 node_modules: Contains all installed libraries and packages
 android: Contains files required to run the app on Android
 ios: Contains files required to run the app on iOS
 App.js: Main file of the application where the UI is created
 package.json: Stores project details, dependencies and scripts
 app.json: Contains application configuration settings
 assets: Stores images, fonts and other media files
 index.js: Entry point of the application 

Rewriting a React Native App
In short: Rewriting a React Native app means changing its existing code to improve its design, features, functionality and performance.

Rewriting can involve modifying a particular part of the application or rebuilding the entire application using a better approach.
Why do we rewrite a React Native app?
- To improve the user interface (UI) and user experience (UX)
- To add new features and functionalities
- To remove unnecessary and outdated code
- To fix existing bugs and errors
- To improve application speed and performance
- To make the code more readable and maintainable
- To create reusable components
- To improve compatibility with Android and iOS devices
- To replace outdated libraries and dependencies
An existing React Native application displays only a simple text message. We can rewrite it by adding buttons, images, input fields, navigation and attractive styling to make it more interactive and user-friendly


Styling React Native Components: Fundamentals of Stylesheet
Styling in React Native is used to make app components attractive by changing their colours, size, spacing, font and layout.

Important points
 StyleSheet: Used to define styles for components
 create(): StyleSheet.create() is used to create and organize styles
 Properties: Controls colour, background, width, height, font size, etc
 Flexbox: Used to arrange components in rows and columns
 Apply Styles: Styles are applied using the style prop



Dynamic Theming in React Native: A Guide to Hooks
In short: Dynamic theming in React Native means changing the app's appearance automatically or manually, such as switching between Light Mode and Dark Mode, without restarting the application

Dynamic theming allows developers to change background colours, text colours, buttons, icons and other UI elements according to the selected theme.
Important points
- Hooks: Used to manage the state and behaviour of the application theme
- useState: Stores and updates the current theme (Light or Dark)
- useEffect: Performs side effects when the theme changes, such as saving the selected theme
- useColorScheme: Detects the device's current Light or Dark Mode
- useContext: Allows multiple components and screens to access the same theme
- Theme Switching: Allows users to change the application's appearance manually
- System Theme: Automatically follows the device's appearance settings
- StyleSheet: Used to define and organize component styles
- Conditional Styling: Applies different styles depending on the selected theme
- Theme Object: Stores common colours, font sizes and other styling properties in one place
- AsyncStorage: Saves the user's theme preference even after closing the application

Advantages of dynamic theming
- Improves user experience
- Provides a personalized application appearance
- Can reduce eye strain in low-light environments
- Improves readability when appropriate contrast is maintained
- May reduce battery consumption on OLED displays when dark colours are used
- Maintains consistent styling across multiple screens
- Makes application styling easier to manage
- Supports modern mobile application design


Organizing Your React Native Project with Multi-File Components
In short: Organizing a React Native project with multi-file components means dividing the application code into separate files and folders instead of writing all the code in a single App.tsx file

This approach makes the application more structured, readable, reusable and easier to maintain


React Native Flexbox Explained: How to Create Powerful Ui
In short: Flexbox is a layout system in React Native used to arrange, align and distribute components on the screen in a flexible and responsive manner

Flexbox helps developers create layouts that automatically adjust according to different screen sizes and device orientations
Important points
- Flexbox: Used to organize UI components inside a container
- Flex Container: The parent component that contains child components
- Flex Items: Child components inside the parent container
- flex: Determines how much available space a component occupies
- flexDirection: Defines the direction in which components are arranged
- justifyContent: Aligns components along the main axis
- alignItems: Aligns components along the cross axis
- alignSelf: Controls the alignment of an individual child component
- flexWrap: Allows components to move to the next line when space is insufficient
- flexGrow: Determines how a component expands to occupy available space
- flexShrink: Determines how a component shrinks when space is insufficient
- flexBasis: Defines the initial size of a component along the main axis
- gap: Provides spacing between child components
- Responsive Layout: Allows UI components to adjust to different screen sizes

Advantages of Flexbox
- Creates flexible and responsive layouts
- Makes component alignment easier
- Supports horizontal and vertical arrangements
- Automatically adjusts components to available space
- Reduces the need for fixed dimensions
- Helps create consistent layouts across Android and iOs
- Makes UI development faster and easier
- Supports complex layouts using nested container
- Improves application design and user experience

A Beginner's Guide to Images in React Native
In short: Images in React Native are used to display pictures, logos, icons, backgrounds and other visual content in mobile applications using the built-in Image component.

React Native supports both local images stored inside the project and remote images loaded from the internet
Important points
- Image Component: Used to display images in a React Native application
- Local Images: Images stored inside the project folder
- Remote Images: Images loaded from an online URL
- source: Specifies the location of the image
- require(): Used to load local images
- uri: Used to specify the URL of a remote image
- resizeMode: Determines how an image fits inside its container
- width and height: Used to define image dimensions
- borderRadius: Used to create rounded or circular images
- ImageBackground: Used to display an image as a background with other components on top
- tintColor: Changes the colour of non-transparent pixels in an image
- opacity: Controls the transparency of an image
- onLoad: Executes a function when an image successfully loads
- onError: Handles image loading error



Styling Cards in React Native
In short: Styling cards in React Native means creating visually attractive containers that display related information, such as images, titles, descriptions and buttons, in an organized manner

Cards are commonly used in mobile applications to present content in a clean, structured and user-friendly format
1. Important points
- View: Acts as the main container for creating a card
- Text: Used to display titles, descriptions and other information
- Image: Used to display pictures inside a card
- StyleSheet: Used to define and organize card styles
- backgroundColor: Sets the background colour of the card
- borderRadius: Creates rounded corners
- padding: Provides space inside the card
- margin: Provides space outside the card
- elevation: Creates a shadow effect on Android devices
- shadowColor: Defines the colour of the shadow
- shadowOpacity: Controls the visibility of the shadow
- shadowRadius: Controls the blur of the shadow
- shadowOffset: Defines the position of the shadow

Advantages of styling cards
- Improves the visual appearance of the application
- Organizes information into separate section
- Makes content easier to read and understand
- Improves user experience
- Supports reusable UI components
- Reduces code duplication
- Helps create professional application designs
- Makes complex information easier to display
- Maintains consistent styling across different screen


TouchableOpacity in React Native
TouchableOpacity is a built-in React Native component that makes text, images, cards and other UI elements clickable

When the user presses the component, its opacity decreases temporarily, providing visual feedback
Important points
- TouchableOpacity: Used to create clickable UI elements
- onPress: Executes a function when the component is pressed
- onLongPress: Executes a function when the component is pressed and held
- activeOpacity: Controls the opacity of the component when pressed
- disabled: Prevents the user from interacting with the component
- onPressIn: Executes when the user starts pressing the component
- onPressOut: Executes when the user releases the component
- style: Allows developers to customize the clickable component
- Visual Feedback: Helps users understand that their touch has been detected
- Custom Buttons: Allows developers to create buttons with customized designs


Making Beautiful Buttons in React Native
In short: Making beautiful buttons in React Native means creating attractive, customizable and interactive buttons using components such as Button, TouchableOpacity, Pressable and StyleSheet

Buttons allow users to perform actions such as submitting forms, navigating between screens, logging in and interacting with the application
Important points
- Button: A built-in React Native component used to create basic buttons
- TouchableOpacity: Creates customizable buttons with an opacity effect when pressed
- Pressable: Provides greater control over touch interactions and visual feedback
- StyleSheet: Used to define and organize button styles
- onPress: Executes a function when the button is pressed
- backgroundColor: Sets the background colour of the button
- borderRadius: Creates rounded button corners
- padding: Provides internal spacing inside the button
- margin: Provides spacing outside the button
- fontSize: Controls the size of the button text


Iteration UI in React Native
In short: Iteration UI in React Native means displaying multiple UI components dynamically by looping through an array of data instead of manually creating each component.

Iteration helps developers display lists, cards, products, employee details and other repeated UI elements efficiently. It reduces code duplication and makes applications easier to maintain.
 Important points
- Iteration: The process of repeatedly accessing elements from an array or collection
- Array: Used to store multiple values or objects
- map(): A JavaScript method used to iterate through an array and generate UI components
- FlatList: A built-in React Native component used to display large lists efficiently
- ScrollView: Allows users to scroll through multiple UI components
- SectionList: Used to display grouped data with section headings
- key: Provides a unique identity to each rendered component
- keyExtractor: Extracts a unique key for each item in a FlatList
- renderItem: Defines how each item should appear in a lis
- data: Specifies the array of information to be displayed
- Dynamic Rendering: Displays UI components based on available data


useState in React Native
In short: useState is a built-in React Hook used to store and manage data inside functional components. It allows developers to update data dynamically and automatically refresh the user interface when the state changes

It is commonly used for counters, forms, buttons, theme switching, login screens and other interactive features
 Important points
- State: Represents data that can change during application execution
- useState: A React Hook used to manage state in functional components
- Initial State: The default value assigned to a state variable
- State Variable: Stores the current value of the state
- Setter Function: Used to update the state value
- Re-rendering: React updates the component when its state changes
- Dynamic UI: Changes the application interface based on state values
- Event Handling: Updates state when users interact with buttons or input fields
- Conditional Rendering: Displays different UI elements depending on the state
- Multiple States: A component can contain multiple useState Hooks

Advantages of useState
- Makes applications dynamic and interactive
- Simplifies state management
- Automatically updates the user interface
- Supports different data types
- Makes form handling easier
- Supports conditional rendering
- Helps manage user interactions
- Improves code readability
- Reduces the need for class components


Logic to Generate Password in React Native
In short: Password generation in React Native means creating random passwords using JavaScript logic, React Hooks and user-selected options such as password length, uppercase letters, lowercase letters, numbers and special characters

A password generator helps users create strong and unique passwords to improve account security.
 Important points
- useState: Used to store the generated password and user-selected options
- TextInput: Allows users to enter the required password length
- String: Stores the characters used for password generation
- Random Number Generation: Used to select random character from a character set
- Math.floor(): Converts a decimal number into an integer by rounding down
- charAt(): Returns a character at a specified index in a string
- For Loop: Repeatedly selects characters until the required password length is reached
- Conditional Statements: Determine which types of characters should be included
- Switch: Allows users to enable or disable password options
- TouchableOpacity: Creates a customized Generate Password butto
- Validation: Checks whether the entered password length and selected options are valid
- Clipboard: Allows users to copy the generated password using a clipboard library
