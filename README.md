# Facial image analysis for deepfake detection

I'm looking at whether a manipulated face leaves a measurable change in the distribution of pixel intensities. A face detector gives me the region to study. The harder question is how much of the difference comes from the edit itself.

I use OpenCV and dlib to locate facial features and compare the same regions across images. I look at the intensity distribution in each region separately, since a small edit can get lost when I average over the whole face.

One thing I'm working on is how to separate changes caused by manipulation from changes in lighting, pose and compression.

This is ongoing research at Western Michigan University. I'm keeping the research code and data private.
