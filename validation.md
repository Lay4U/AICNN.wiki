안녕하세요
validation dataset은 train dataset으로 학습을 진행할 때, 모델이 얼마나 일반화된 성능을 갖는 지 확인할 때 사용됩니다.
그래서 validation dataset의 loss를 낮추는 방향으로 학습되길 바라죠. 만약 위 그래프처럼 train dataset에서의 loss는 낮아지는데, validation dataset에서의 loss가 높아지면 이는 모델이 과적합되었다고 판단할 수 있습니다.

한편, 사람이 validation dataset의 loss를 낮추려는 의도를 갖고 학습시켰기 때문에, 완전히 새로운 데이터로 모델의 성능을 검정할 필요가 있습니다. 이는 현장에 모델을 적용했을 때의 정확도를 말해요. 여기에 test dataset이 사용된다고 볼 수 있죠.
정리하자면 train dataset - validation dataset - test dataset 순으로 실세계에서의 데이터와 가깝다고 생각하시면됩니다.
(또한 모델 성능에 대한 챌린지에서는 train dataset만 주고, test dataset의 정답(라벨)을 알려주지 않아요. 이때도 모델의 성능 확인을 위해 train dataset의 일부를 validation dataset으로 사용합니다.)

하지만 요새는 validation dataset을 따로 안두고 바로 test dataset으로 평가하는 방법을 상당히 많이 사용하고있습니다. 사실상 validation dataset도 모델 학습에 사용하는게, test dataset에서의 성능을 높이는데에 도움이 되기 때문이에요. 이번 프로젝트는 교육을 위해 정석적인 방법으로 dataset을 세 등분했습니다.

결과적으로 train dataset의 accuracy는 모델이 주어진 데이터를 충분히 학습할 수 있다는 것을 보여주고, validation/test dataset의 accuracy는 모델이 새로운 데이터에서도 얼마나 잘 예측하는 지 보여줍니다. 결국에 모델의 예측 정확도 성능은 test dataset의 accuracy로만 결정됩니다.
그리고 최적의 결과 그래프는 train loss와 validation/test loss가 어느정도 같이 줄어야합니다.
 
두서없이 쓰다보니 너무 길게 썼네요..
더 궁금하신점 있으면 또 질문해주세요.