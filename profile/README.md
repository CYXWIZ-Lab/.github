<div align="center">

<img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/logo.png" alt="CYXWIZ" width="96" />

# CYXWIZ

**Intelligence that stays yours.**

Enterprise AI, secure information systems and controlled AI workflows for enterprises and governments,
running on your premises or in your cloud. Built in the UAE, for the world.

[Website](https://cyxwiz.ai) · [Products](https://cyxwiz.ai/products/) · [Solutions](https://cyxwiz.ai/solutions/) · [Engine docs](https://github.com/CYXWIZ-Lab/CYXWIZ/tree/master/docs) · [Download the Engine](https://github.com/CYXWIZ-Lab/CYXWIZ/releases) · [Contact](https://cyxwiz.ai/contact/)

</div>

---

<div align="center">
<a href="https://cyxwiz.ai/media/v/hero-train-resnet.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/engine-training.webp" alt="Training ResNet, watched live in the CyxWiz Engine Studio Debugger" width="820" /></a>
<br />
<sub>Training ResNet, watched live in the Studio Debugger of CyxWiz Engine · 3× speed · <a href="https://cyxwiz.ai/media/v/hero-train-resnet.mp4">full video</a></sub>
</div>

## What we do

We build AI systems that an organisation owns and controls, and we build them on technology we make ourselves.

- **AI workflows and document automation**: extraction, classification, routing and retrieval on approved data, with people reviewing the decisions that matter.
- **Data pipelines and operational dashboards**: validated pipelines, repeatable reporting and alerts around agreed business questions.
- **Custom backend and business systems**: APIs, integrations and internal applications built around a defined workflow.
- **Controlled developer-AI integration**: clear boundaries for source code, prompts, generated output and access.

Every engagement starts small: we study one decision and your data, build a working model on it, measure it the way you decide, then put it into production on your infrastructure and train your team.

## Built with our own technology

Each clip is a real run in CyxWiz Engine. Click one for the full video.

<table>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="https://cyxwiz.ai/media/v/cheetah.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/cheetah-169.webp" alt="A simulated robot learning to run" width="100%" /></a>
      <br /><b>Acts in the physical world</b>
      <br /><sub>Control learned in simulation first · 1M practice steps, above the published reference</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://cyxwiz.ai/media/v/digits.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/digits-169.webp" alt="Handwritten digit recognition" width="100%" /></a>
      <br /><b>Sees what matters</b>
      <br /><sub>Vision that learns from your images · 98.3% on 1,007 handwritten digits it never saw</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://cyxwiz.ai/media/v/explain.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/explain-169.webp" alt="Explanations of a model's answers" width="100%" /></a>
      <br /><b>Explains itself</b>
      <br /><sub>Grad-CAM, saliency and integrated gradients on every mistake</sub>
    </td>
  </tr>
  <tr>
    <td width="33%" align="center" valign="top">
      <a href="https://cyxwiz.ai/media/v/energy-forecast.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/energy-forecast-169.webp" alt="Energy demand forecast" width="100%" /></a>
      <br /><b>Forecasts</b>
      <br /><sub>Demand every 15 minutes from a week of meter readings · 15% lower error than "same as yesterday"</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://cyxwiz.ai/media/v/truck-failures.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/truck-failures-169.webp" alt="Predicting truck failures from sensor readings" width="100%" /></a>
      <br /><b>Anticipates failures</b>
      <br /><sub>From 170 sensor readings, before the truck reaches the road · caught 361 of 375 failures</sub>
    </td>
    <td width="33%" align="center" valign="top">
      <a href="https://cyxwiz.ai/media/v/segments.mp4"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/segments-169.webp" alt="Customer segments found by behaviour" width="100%" /></a>
      <br /><b>Understands customers</b>
      <br /><sub>Groups customers by how they behave · 248 customers, 4 segments found</sub>
    </td>
  </tr>
</table>

## Open-source projects

| Project | What it is | Status | Licence |
| --- | --- | --- | --- |
| [**CyxWiz Engine**](https://github.com/CYXWIZ-Lab/CYXWIZ) | A visual machine-learning workspace: build a model as a graph, prepare data, train on NVIDIA, AMD or Intel graphics or the CPU, watch training live, explain the results and export the model. Includes the Compute Node for training on other machines. | Alpha, [free to download](https://github.com/CYXWIZ-Lab/CYXWIZ/releases) | [AGPL-3.0](https://github.com/CYXWIZ-Lab/CYXWIZ/blob/master/LICENSE) |
| [**CyxCloud**](https://github.com/CYXWIZ-Lab/cyxcloud) | Distributed storage for files and training datasets, with an S3-style gateway and a command-line client. | Technical preview | [MIT](https://github.com/CYXWIZ-Lab/cyxcloud/blob/main/LICENSE) |
| [**CyxSheath**](https://github.com/CYXWIZ-Lab/cyxsheath) | Research on fail-closed supervision of AI coding agents: it freezes the task, runs changes in isolation, checks them independently and accepts, rejects or abstains. | Research | Not published yet |

CyxCloud from the command line:

```bash
cyxcloud login --server <server-address>
cyxcloud dataset put ./my-images --name my-images
```

The Engine's [documentation](https://github.com/CYXWIZ-Lab/CYXWIZ/tree/master/docs) covers installing it, the tutorials, every node, the Python library, the plugin SDK, the Compute Node and CyxCloud.

## Research

<table>
  <tr>
    <td width="45%"><img src="https://raw.githubusercontent.com/CYXWIZ-Lab/.github/main/profile/assets/cyxsim.jpg" alt="CyxSim Studio: a simulated kitchen with a robot arm" width="100%" /></td>
    <td valign="top">
      <b>CyxSim</b> (research)<br />
      Robots and machines built and simulated before the real thing: a kitchen with a robot arm and a walking robot, a sorting cell designed before the factory. Simulation runs feed training in CyxWiz Engine.
    </td>
  </tr>
</table>

## Work with us

- **Projects, products and partnerships:** [cyxwiz.ai/contact](https://cyxwiz.ai/contact/) or [contact@cyxwiz.ai](mailto:contact@cyxwiz.ai)
- **Questions about a repository:** open an issue in that repository
- **Sponsor the open-source projects:** [github.com/sponsors/CYXWIZ-Lab](https://github.com/sponsors/CYXWIZ-Lab)
- Abu Dhabi, United Arab Emirates

Licensing is per repository: the licence file in each repository is the one that applies. Third-party components keep their own licences.

<sub>© 2026 CYXWIZ COMPUTER SYSTEMS L.L.C - S.P.C</sub>
