## Functional requirements

Todo....

## Non-functional requirements

### 1. Performance
- **Efficiency:** The component must load and render quickly, ensuring it does not negatively impact page load times or overall system performance.
- **Lightweight:** The component should be optimized for minimal file size, avoiding unnecessary dependencies.
- **Lazy Loading:** Support lazy loading if applicable, ensuring that components are only loaded when required.

### 2. Scalability
- **Modular:** The component should be designed in a way that allows easy scaling, with reusable subcomponents that can be combined or extended.
- **Flexible Configurability:** The component should allow for different configurations and support various use cases across multiple projects without rework.
- **Extensibility:** New features should be easily added without extensive reworking of the original component.

### 3. Maintainability
- **Code Readability:** The component should be written in a clear, well-documented, and easily understandable manner to ensure long-term maintainability by various developers. Use the Prettier config from the Green repository.
- Version Control: Maintain version control to track changes, allowing for updates and rollbacks without breaking functionality.
- Testability: The component should be structured to support easy unit testing, ensuring that modifications can be tested without affecting the rest of the system.
- Code Reviews: Follow best practices by reading the README in the relevant GitHub repository (e.g., https://github.com/sebgroup/green). Get the component reviewed by the appropriate team.

### 4. Compatibility
- **Cross-browser Compatibility:** The component must be compatible with all modern web browsers and degrade gracefully for older or unsupported browsers.
- **Responsive Design:** The component should be responsive, ensuring optimal display across different screen sizes and device types.
- **Mobile Testing:** Ensure the component works properly on both mobile and desktop. Test the component on a 375px screen (iPhone or Figma prototype). Check whether it is a web or native component, and understand its implications.
- **Accessibility:** Ensure compliance with accessibility standards (WCAG 2.1). Specific actions:
 - **Tab Order:** Make sure the tab order is correct for keyboard navigation.
 - **Headings:** Verify the correct order of headings.
 - **Zoom:** Test the component with Zoom to ensure it scales correctly.
 - **Screen Reader:** Test the component with a screen reader on both desktop and mobile.
 - **Contrast:** Ensure contrast ratios are appropriate.
 - **Focus:** Ensure that the component has appropriate focus states and focus-visible.
- **Review:** Get the component reviewed by an accessibility expert (e.g., Ola Grönlund).

### 5. Usability
- **Consistency:** The component should follow design and UX principles that ensure consistency with the overall design system, including typography, color schemes, and interaction patterns.
- **Intuitiveness:** It should be intuitive to use for both developers integrating it and end-users interacting with it.
- **Documentation:** Provide clear documentation and examples for developers to understand how to implement and customize the component effectively.
- **Naming:** Research similar components to ensure the component name aligns with SEB's standards.
- **Headers:** When contributing to seb.io, start with the default headers.
- **Review:** Review documentation with the appropriate team (Green Coaching or separate meeting).
- **UX Writing:** Follow the writing guidelines for UX copy:
 - **Guidelines:** Read writing guidelines for similar components at seb.io.
 - **Contribute:** Contribute to guidelines for UX writing of the new feature in the Design Library.
 - **Labeling:** Avoid using tooltips for labels; make labels clear and self-explanatory.
 - **Review:** Check with the UX Writing manager/team (Green Coaching or a separate meeting).
 - **UX Review:** Ensure UX follows contribution guidelines, including having a mobile-first approach and testing for desktop use. Review the component with the UX team (e.g., Conny Andersson) and in user tests for the flow.

### 6. Security
- **Data Integrity:** The component must safeguard the integrity of any data it processes, especially in cases where input or user interactions are involved.
- **Avoiding Vulnerabilities:** The component should not introduce security vulnerabilities like XSS (Cross-Site Scripting) or injection attacks, particularly when dealing with dynamic data or user input.

### 7. Localization
- **Internationalization Support:** The component should support localization, ensuring that it can be easily adapted to various languages, cultures, and regions without requiring major changes to the underlying structure.

### 8. Reusability
- **Atomic Design Principles:** The component should be built with reusability in mind, following atomic design principles where smaller components are easily combined into more complex ones.
- **Uniformity:** The component should be designed so that it can be reused across multiple projects without modification.

### 9. Visual Design
- **2023 Design Standards:** Ensure the component follows the current visual design standards (2023 design). If necessary, transitional styles matching 2016 design should be supported.
- **Mobile First:** Have a mobile-first approach to visual design. Test on mobile devices and Figma prototypes.
- **Visual Review:** Get the visual design reviewed by the visual design manager/team to ensure alignment with SEB standards.

### 10. Code
- **Styling:** Implement both 2023 styling and transitional styles (2016).
- **Accessibility in Code:** Ensure accessibility compliance (test in screen reader, keyboard navigation, etc.) according to WCAG 2.1 standards.
- **Unit/Component Testing:** Write unit and component tests for all relevant functionalities.
- **Storybook:** Ensure the component has well-documented stories in Storybook for developers. Include documentation in Storybook as well.

### 11. Documentation
- **Component Name:** Research similar components and name them in a way that aligns with SEB’s design language.
- **Use Cases:** Ensure the component is applicable across multiple use cases.
- **Default Headers:** Follow standard contribution guidelines, starting with default headers when documenting on seb.io.
- **Review:** Ensure all documentation is reviewed by the Green team or a relevant team during Green Coaching or a separate meeting.
- **Figma:** For Figma components, include placeholders, create necessary component variants, and ensure properties are intuitive and resizable. Write a description ("How to use this component") and include a link to the Design Library.