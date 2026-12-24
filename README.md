# Nanchiku

I'm an infrastructure engineer focused on AWS and networking. On the application side, I built [tmpchat](#tmpchat), a WebSocket chat app.

I'm currently exploring cloud-native technologies, especially Kubernetes and Argo CD.

[Qiita](https://qiita.com/Nanchiku) · [Credly](https://www.credly.com/users/kizuku-sunami) · [Kaggle](https://www.kaggle.com/kizukusunami)

## Selected projects

### [aws-aidlc-daimonji](https://github.com/fengyinqiye-star/aws-aidlc-daimonji) · Hackathon team project

I built the AWS infrastructure and deployment pipeline for our team. I used Terraform to define the development environment and GitHub Actions to automate testing and deployment. I also wrote a guide so teammates could build and test the backend locally.

[Infrastructure design #24](https://github.com/fengyinqiye-star/aws-aidlc-daimonji/pull/24) · [Terraform and CI/CD #25](https://github.com/fengyinqiye-star/aws-aidlc-daimonji/pull/25) · [Build and test guide #26](https://github.com/fengyinqiye-star/aws-aidlc-daimonji/pull/26)

### tmpchat

My goal was to let people open a temporary chat room without creating an account. To keep costs low when the rooms are empty, I switched from my original AWS design to Cloudflare Workers for the API and Durable Objects for managing connections in each room.

[Why I chose Cloudflare over AWS for tmpchat (in Japanese)](https://qiita.com/Nanchiku/items/12b8b98fed8e8abaa64e)
