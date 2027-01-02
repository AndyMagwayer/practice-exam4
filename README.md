# practice-exam4

## Check whether the card transition is valid

The social-card block in [main.css](practice-startkit/styles/main.css) contains `transition: 0.5px` and `top: 0`, but no positioned state or transition target. A length is not a valid transition duration. If adding a lift effect later, declare a time such as `0.5s` and animate a specific property; check the computed transition rather than assuming the current pointer cursor indicates animation.
