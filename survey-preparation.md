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
to manipulation or not.Here they uses a set of encoder-decoder with shared weight for encoder network which have been widely applied for dimensionality reduction and image
compression, is used in the training and generation phase of the Deepfake video.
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
Here they  proposed a method based on the observations that current DeepFake algorithm can only generate images of limited resolutions, which need to be further warped to match
the original faces in the source video. Such transforms leave
distinctive artifacts (RESOLUTION INCONSISTENCY) in the resulting DeepFake videos, and
we show that they can be effectively captured by convolutional neural networks (CNN). 
### Advantage:
1. Less time consuming and resource demanding
2. More Robust.
## Deep Learning for Deepfakes Creation and Detection (25th sep 2018)
Here they present a survey of different algorithm for creation and detection of deepfake. The first attempt of deepfake creation was FakeApp, developed by a Reddit user using
auto encoder-decoder pairing structure. In that method, the auto encoder extracts latent features of
face images and the decoder is used to reconstruct the face images. To swap faces between source images
and target images, there is a need of two encoder-decoder pairs where each pair is used to train on an image
set, and the encoder's parameters are shared between two network pairs. In other words, two pairs have the
same encoder network. two tables are important
## On the Generalization of GAN Image Forensics (2019)
In this paper, they use the pre-processed image of the authentic and the fake ones to train the CNN network. By applying similar image level pre-processing to both real and fake images, unstable low
level noise cues are destroyed, and the forensics model is forced to learn
more intrinsic features to classify the generated and real face images. A key difference of this method from other GAN
related methods is that here they use an image pre-processing step in the training stage
to destroy low level unstable artifact of GAN images and force the forensics
discriminator to focus on more intrinsic forensic clues. Here by doing so they improve the generalization capabilities. This approach was difficult to implement and has got only some preliminary results.
## Fake News Detection using Convolution Neural Network in Deep Learning (2019)
In this paper, they explored the different Machine learning models like Naïve Bayes, K nearest neighbors, Decision tree, Random forest and Deep Learning networks like Shallow Convolutional Neural Networks (CNN), Very Deep Convolutional Neural Network (VDCNN), Long Short-Term Memory Network (LSTM), Gated Recurrent Unit Network (GRU),
Combination of Convolutional Neural Network with Long Short-Term Memory (CNN-LSTM) and Convolutional
Neural Network with Gated Recurrent Unit (CNN-LSTM). They also explored the benefit of feature extraction, features
like n-gram, TF-IDF features were extracted, the effective of word embedding’s and word2vec features in Deep Neural networks and also explored the use of select best and chi2 for
feature extraction in Machine learning model.
## Hybrid LSTM and Encoder-Decoder Architecture for Detection of Image Forgeries (2019)
This paper proposes a high-confidence manipulation localization architecture which utilizes resampling features (used to capture
artifacts like JPEG quality loss, up sampling, down sampling, rotation, and shearing), Long-Short Term Memory (LSTM) cells, and encoder-decoder network to distinguish whether the specific region of the image is manipulated or not. Here they use a spatial map and the frequency domain correlation to determine the discriminative characteristics of the manipulated and non manipulated regions by combining the effort of LSTM and Encoder network.Finally, decoder network learns the mapping from low-resolution feature maps to pixel-wise predictions for image tamper detection. Through this work, they also present a dataset that can be used in further research work on media forensics. With several experiment conducted with different dataset, they brought up to a conclusion that their scheme was efficiently segment various types of manipulations including copy-move, object removal and splicing.
## Recurrent Convolutional Strategies for Face Manipulation Detection in Video (2018)
Here in this paper, they uses a combination of variations in RNN models along with domain specific face pre-processing techniques through extensive experimentation to obtain state-of-the-art performance on publicly available video based facial manipulation benchmarks generated through FakeApp, Face2Face and FaceSwap and the evaluation shows an accuracy of 4.55%.
## Video content authentication techniques: a comprehensive survey (2017)
This paper gives a detailed survey on the various passive-blind video content authentication,
with primary focus on forgery/tamper detection,video re-capture and phylogeny detection, and video anti-forensics
and counter anti-forensics. They provide an overview of all the recent techniques that will be helpful for all researchers and practitioners already working in the field of digital video forensics. Along with the analysis of each technique’s most consequential drawbacks and practical advantages, the limitations that need to be overcome in the long-term perspective and some open issues that require immediate attention have also been discussed. They have also explored some of the interconnected domains such as video up-conversion, phylogeny, and re-capture detection.
## Capsule-Forensics: Using Capsule Networks to detect Forged Images and Videos (2018)
Here in this paper, they use a capsule network to detect various kinds of spoofs, from replay
attacks using printed images or recorded videos to computer generated videos using deep convolutional neural networks. This experiment brings up the feasibility of generating a common detection technique which can be used to detect the forgery in the videos as well as images. Here the capsule network can be used in domain along with computer vision where they use random noise samples in the training phase. The main aim of this work to protect the random samples against machine attacks as well as mixed attacks.
## Unsupervised Representation Learning with Deep Convolution Generative Adversarial Networks (2016)
Here they give up a deep convolution neural network and brings up the advancement in the unsupervised learning when compared to the supervised machine learning like the convolutional neural network along which has seen huge adoption in computer vision applications.
## Active Generative Adversarial Network for Image Classification (2019)
Active learning is an approach to acquire annotations for data from a human reactions by selecting informative samples with a high probability to enhance performance. This model is implemented to generate a labels to the data in a cheaper manner. Here for each samples a reward will be assigned by the classifier trained with these pre-existing labels and these rewards can be used to guide a conditional GAN to generate informative samples with a higher
probability for a certain label. Finally with the evaluation of this model, the the effectiveness of the model can be estimated showing that the generated samples are capable of improving the classification performance in popular image classification tasks.
## Swapped Face Detection using Deep Learning and Subjective Assessment (2019)
In this paper, they proposed a face swapping detection system using deep learning which shows 96% positive result with few false alarms. when compared with the other existing systems, along with the detection of the face swapping this model also evaluate the uncertainty in each prediction which is very much critical in evaluation of the performance of the system. Inorder to improve this predictability, they have set a website to review the human response over the dataset by collecting pairwise comparisons of images from human subjects.Based on these comparisons, images are ranked from most real to most fake. Then this ranking is compared with the outputs from our automatic model, showing good, but imperfect, correspondence with linear correlations greater than 0.75. This experiment results shows that this proposed model is much better when compared to the existing systems.
 




