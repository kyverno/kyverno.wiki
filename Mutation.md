Policy has several ways to mutate the resource:
* [Mutation overlays](https://github.com/kyverno/kube-policy/wiki/Mutation-Overlay)
* [Patches](https://github.com/kyverno/kyverno/wiki/Patch)

Patches are implemented due to the JSON-patch specification ([RFC6902](https://tools.ietf.org/html/rfc6902)). 
Overlays are more user-friendly - they look like resource in yaml, but with necessary corrections to be mutated.