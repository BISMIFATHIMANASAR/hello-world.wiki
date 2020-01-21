# Related works on Deepfake video detection
## Detection of Deepfake video manipulation (2018)
Here PRNU (Photo Response Non-Uniformity) analysis is used for its effectiveness at detecting Deepfake video manipulation. PRNU analysis shows a significant difference in mean normalized cross correlation scores between authentic videos and deepfake. Here the videos are divided into different frames and the frames corresponding to the face is cropped and the mean correlation is calculated between the authentic and deepfake one to determine which one is fake and which is not. This can be also used to determine the amount of tampering.
### current authentication efforts
No academic papers could be found on the detection of Deepfakes, although efforts has been brought up to detect and remove them on websites such as Gyfcat [Matsakis, 2018]. Gyfcat attempts to use artificial intelligence and
facial recognition software to spot inconsistencies in the facial area of an uploaded video. If such a video is found, but the faces of
the original and the newly uploaded video do not match, then the software concludes that the new video has
been manipulated [Matsakis, 2018].
## Deepfake Video Detection Using Recurrent Neural Networks (2018)
Here they developed an automated deepfake detection technique where they use uses a convolutional
neural network (CNN) to extract frame-level features which is then used to train a recurrent neural network
(RNN) that learns to classify if a video has been subject
to manipulation or not.Here they uses a set of encoder-decoder with shared weight for encoder network which is used in the training and generation phase of the Deepfake video.
### challenges in using Encoder-Decoder combination.
1. Lack of temporal awareness is the source of
multiple anomalies:Because
the auto encoder is used frame-by-frame, it is completely
unaware of any previous generated face that it may have
created.
2. The inconsistencies existing with the face encoder: The Encoder is not aware of the
skin or other scene information it is very common to have
boundary effects due to a seamed fusion between the new
face and the rest of the frame.
3. visually inconsistent: Multiple camera views, differences in lightning conditions
or simply the use of different video codecs makes
it difficult for auto encoders to produce realistic faces under
all conditions.
4. The most prominent is an inconsistent
choice of illuminants between scenes with frames, with
leads to a flickering phenomenon in the face region common
to the majority of fake videos.
### Solution: Using Convolutional LSTM
This usually consist of a CNN for frame feature extraction and LSTM for temporal sequence analysis.
### challenge of the proposed system : works on only small video data smaller as 2sec.
## A Review of Video Forgery and Its Detection (2018)
Here they give up a brief knowledge on the video forgery, different types of video forgery and its detection both active method including digital watermarking and digital signature and the general passive method comprises of Frame Extraction, Feature Extraction followed by Overlapping Block Matching which culminates into final decisive step that gives output result about Forgery Detection and its location.
## Exposing DeepFake Videos By Detecting Face Warping Artifacts (2019)
