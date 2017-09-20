To maintain our Modal the best way, we'll promote it to a top level component which is reachable by the whole app.

The goal is to work through configuration rather that having a soup of components.

## Modal Component { MODAL_TYPE }

**This component is the main container component:**
- it only wants to know to modal type
- it will get the modal type from the constants file
- it will get the correct modal config and pass it on
- it will dispatch the correct actions during and after completion of the modal form

**The modal has 3 subscomponents:**
- ModalHeader
- ModalContent
- ModalFooter

**ModalState:**
- gets instantiated by modalReducer
- will contain data provided by user (onChange)
- will keep track of currentStep
- gets emptied out on modal success or when user chooses different modal (we could add an extra step if modal type is the same and modal state has contents)


## ModalHeader Component { modalConfig, currentStep }
- extracts title, subtitle and icon from modalConfig and shows relevant data

## ModalContent { modalConfig, currentStep, (actions) }
- gets the actions if needed from Modal, and dispatches them when needed
- shows relevant component by step (filters through the steps)
- pushes data through reducer onto ModalState

## ModalFooter { (modalConfig, currentStep) }
- shows correct step pagenr
- conditionally shows back, next, finalise
- if no props -> always finalise

## ModalConfig

> Example ModalConfig.js

```javascript
export const EDITOR_MODAL_IMAGE = {
  title: 'string or constant',
  icon: 'constant',
  contentCentered: 'boolean',
  actions: 'reference to actions',
  step: [
    {
      subtitle: 'string or constant',
      component: 'react component'
    },
    {
      diverge: {
        uploadFromDevice: {
          subtitle: 'string or constant',
          component: 'react component'
        },
        pasteLinkFromUrl: {
          subtitle: 'string or constant',
          component: 'react component'
        },
        selectImageFromGallery: {
          subtitle: 'string or constant',
          component: 'react component'
        }
      }
    },
    {
      subtitle: 'string or constant',
      component: 'react component'
    },
    {
      subtitle: 'string or constant',
      component: 'react component'
    },
  ]
};
```

## Example of Component Hierarchy Image Step

- \<Modal\>
  - \<ModalHeader\> ...
  - \<ModalContent\>
    - \< ? ImageModalFinal\>
      - \<DescriptionTextArea labelLeft\>
      - \<AlignMentArea labelLeft\>
      - \<TextInput labelLeft\>
  - \<ModalFooter\> ...


Legend: 
- < > : component
- ... : this component has children that are not specified here
- ?   : specified by config

I hope you get the picture. This allows us to have components that only concern themselves with their sole purpose. Testing and other fun stuff should be easier as well.
Cheers.