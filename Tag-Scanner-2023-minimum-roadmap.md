This roadmap is a followup to the original complete version. This revised version details the minimum of work that should be put into the Tag Scanner in 2023.

### Targeted improvements to signs
This work item is more of a maintenance task than anything else, and we implemented improvements here during december 2022 and early january 2023 (mostly testing). One example is line tags. We have a work item going for line tags, but it is still in refinement because we have found 2 different syntaxes on these types of signs, and there may be more.

https://dev.azure.com/EquinorASA/DT%20%E2%80%93%20Digital%20Twin/_backlogs/backlog/Ditto/Epics/?workitem=89356

The time it takes to complete this is unknown as we do not know all variants to full extent.

### Optimize image capture
In the previous version, I made a recommendation to implement paralell captures in order to speed up the photo capture part of the scanner. This part can take longer on older devices because the 5 images that are captured are all postprocessed in sequence.

However, looking at the user statistics, we have calculated that it only takes about 1.2 images (or between 1 or 2 images) in order to get a successfull hit. Therefore, instead of doing paralell processing of 5 images, we can instead do a sequentuial process of 2 images. Furthermore, we can shorten the baseline scanning period from 2 seconds to just 1 second. This will give the tag scanner a nice speed boost for the users.

The estimated time to complete this is around _half a sprint given development and testing_.

### Use Azure Computer Vision 4.5
We should at some point upgrade from 3.5 to 4.5 as it will no doubt improve the hit rate. The 4.5 is currently in public preview, so an upgrade should come when it is production ready.

An upgrade should not take more than half a sprint to complete.
