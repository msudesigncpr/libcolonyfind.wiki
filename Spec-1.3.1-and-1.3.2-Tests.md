Specification-level testing for Specs 1.3.1 and 1.3.2
Refer to the [req doc](https://github.com/msudesigncpr/datasheets/blob/tonic/reference/req-doc.md) for more info


The computer vision subsystem these were run through was isolated from the process control software. At the time of writing, the computer vision subsystem is nominally integrated into the process control software, but is not stable. The process control software is also not a part of this test.

These images were passed through the computer vision subsystem, and annotated images were visually observed. In [fig. 1](https://github.com/msudesigncpr/libcolonyfind/assets/80931988/2f4716b0-94a1-4c12-93da-45b78e8aad5a)
, all detected colonies are encircled with a black circle. In [fig. 2](https://github.com/msudesigncpr/libcolonyfind/assets/80931988/cf32d506-edc9-4453-972e-8e231f6a89fa), all colonies too close to be sampled from were removed.



The colonies in fig. 2 were used for this test. Out of these four images, all colonies viable for sampling were detected, none were false positives. This is to say all circles were dead-on, and there was little need to develop a mm-deviance test as was previously employed. Furthermore, at the time of writing, the GSD has changed since this test took place. This would have rendered any such test pointless, as the mm deviance tests entirely depends on the accuracy of the GSD in both the x and y directions.

Some definitions:

A "valid colony" means "not a doublet colony and not a sub-1-mm colony"

A "false positive" means "not a bubble, or otherwise empty agar".

A "doublet" colony is any colony that has visibly grown into another colony

Spec 1.3.1 states that: "Target colonies must be valid colonies with a reliability of 95% or better, where a valid colony is defined as a colony that is not within a user-specified minimum distance of another colony"

As the valid colony rate for the coordinates in fig. 2 is 100%, this spec passes

Spec 1.3.2 states that: "System must have a false positive rate for target colonies of 5% or less."

As the false positive rate for target colonies is 0%, this spec passes

Some numbers:

- There are 101 "valid" colonies in the four images. All of these were detected

- There are 10 doublet colonies

- There are 6 bubbles. These caused problems for the previous computer vision methodology

- There is 1 colony that... fell apart... or two colonies that grew weird...? not a biologist, but it is an invalid colony for our purposes. we could not sample from colonies like this reliably. This was not detected as a colony.

- One image has hundreds of tiny, dense, low-contrast colonies that could never be sampled from because of hardware and software limits. The computer vision system was able to detect many of these, and was dead-on with their size. These small invalid colonies were thresholded out based on size. These colonies presented a massive issue for the last computer vision methodology, and would make the CNN think there were a few very, very large colonies on the dish. Suboptimal. This is no longer the case.