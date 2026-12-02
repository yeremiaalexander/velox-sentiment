
# Velox Sentiment | AI-Powered Customer Feedback Analytics

### Local vs. Cloud LLMs — Comparative Performance & Business Intelligence Analysis

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_AI-black)
![Groq](https://img.shields.io/badge/Groq-Cloud_AI-F55036)
![Data Analytics](https://img.shields.io/badge/Data-Analytics-blue)
![Business Intelligence](https://img.shields.io/badge/Business-Intelligence-purple)

## Executive Summary

**How can businesses leverage AI to transform large volumes of unstructured customer feedback into actionable insights while balancing analytical reliability, processing speed and operational costs?**

Velox Sentiment is an end-to-end analytics project evaluating local and cloud-based Large Language Model (LLM) solutions for aspect-based sentiment analysis of restaurant customer reviews.

The project benchmarks **Ollama (local)** and **Groq (cloud)** across sentiment scoring consistency, prediction coverage, operational efficiency and economic feasibility to support data-driven AI deployment decisions.

### Key Results

| Performance Indicator | Result |
|---|---:|
| Cloud processing speed advantage | **6.1× faster** |
| Projected processing time reduction | **83.7%** |
| Projected time saved per 50,000 reviews | **51.4 hours** |
| Estimated cloud API cost per 50,000 reviews | **$11.67** |
| Ollama ambience coverage advantage | **+40.8 percentage points** |
| Overall inter-model Mean Absolute Error | **0.189** |

**Strategic recommendation:** Pilot a hybrid AI deployment strategy that combines the operational efficiency of cloud-based inference with the broader prediction coverage of local inference.

[Read the Full Business Analysis Report (PDF)](FInal%20Report%20.pdf)

---

## 1. Business Problem

Businesses collect substantial amounts of customer feedback through online reviews. However, manually analyzing this information is time-consuming, difficult to scale and potentially inconsistent.

While AI-powered sentiment analysis offers an opportunity to automate this process, selecting an appropriate AI solution requires more than evaluating its ability to generate responses.

Organizations must consider several business-critical questions:

- How consistently do different AI solutions interpret customer sentiment?
- How comprehensively do they extract relevant customer feedback?
- How quickly can they process large volumes of reviews?
- What are the financial and operational implications of local versus cloud deployment?
- Can a hybrid approach offer a better balance between analytical performance and operational efficiency?

This project addresses these questions through quantitative analysis and business-oriented performance evaluation.

## 2. Project Objectives

- Transform unstructured restaurant reviews into structured sentiment data.
- Evaluate sentiment scoring consistency across local and cloud-based AI solutions.
- Establish a human-labeled reference dataset for evaluation.
- Assess prediction coverage across five customer experience dimensions.
- Identify and investigate significant scoring disagreements.
- Benchmark processing speed and operational performance.
- Simulate processing requirements and expenditure for 50,000 customer reviews.
- Develop an evidence-based AI deployment recommendation.

## 3. Technology Stack

| Technology | Application |
|---|---|
| Python | Data processing and analytical workflows |
| Pandas | Data manipulation, merging and aggregation |
| NumPy | Numerical analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Ollama | Local LLM inference |
| Groq API | Cloud-based LLM inference |
| Jupyter Notebook | Exploratory analysis and experimentation |
| Conda | Environment management |
| Git & GitHub | Version control and documentation |

## 4. Analytical Workflow

```mermaid
flowchart TD
    A[Raw Customer Reviews] --> B[Data Preparation]
    B --> C[Human Reference Labels]
    B --> D[Local Inference - Ollama]
    B --> E[Cloud Inference - Groq]
    C --> F[Data Validation and Integration]
    D --> F
    E --> F
    F --> G[Analytical Performance]
    F --> H[Operational Performance]
    G --> I[Business Insights]
    H --> I
    I --> J[Strategic Recommendation]
```

### Data Preparation & Validation

- Structured customer reviews using unique review identifiers.
- Prepared human-labeled reference data.
- Combined local and cloud-generated sentiment predictions.
- Evaluated missing predictions and review identifier consistency.
- Used unique reference review IDs to prevent inflated prediction coverage.

### Data Quality Investigation

During the initial evaluation, prediction coverage exceeded 100% because the calculation compared non-null prediction rows against the number of unique reference reviews.

To address this issue, the methodology was refined by:

1. Establishing a set of unique reference review identifiers.
2. Restricting predictions to matching reference identifiers.
3. Counting unique review IDs with valid sentiment predictions.
4. Recalculating coverage using a consistent reference population.

This correction ensured that prediction coverage remained within its valid mathematical range and improved the reliability of the comparative evaluation.

### Aspect-Based Sentiment Analysis

Rather than assigning a single sentiment label to an entire review, the project evaluates five individual customer experience dimensions:

| Aspect | Business Context |
|---|---|
| Food | Product quality, taste and customer satisfaction |
| Service | Staff performance and service experience |
| Price | Perceived value and affordability |
| Ambience | Restaurant atmosphere and environment |
| Overall | General customer experience |

Sentiment scores range from **−1 (negative) to +1 (positive)**, with zero representing neutral sentiment.

This approach enables businesses to identify specific operational improvement opportunities that may be overlooked by traditional overall sentiment analysis.

## 5. Analytical Performance

### 5.1 Sentiment Scoring Consistency

Mean Absolute Error (MAE) was used to quantify the average absolute difference between sentiment scores generated by the two AI solutions.

![Sentiment Scoring Disagreement](visualizations/sentiment_disagreement.png)

| Category | MAE | Disagreement |
|---|---:|---|
| Food | 0.206 | High |
| Service | 0.194 | Moderate |
| Price | 0.200 | Moderate |
| Ambience | **0.275** | High |
| Overall | **0.189** | Moderate |

The overall MAE of **0.189** indicates moderate disagreement under the project's evaluation thresholds. Ambience exhibits the highest scoring disagreement, followed by food.

The standard deviation of overall absolute score differences is approximately **0.172**, indicating variability in the level of agreement across individual reviews.

#### Evaluation Thresholds

| MAE Range | Interpretation |
|---|---|
| Below 0.10 | Low average disagreement |
| 0.10–0.20 | Moderate average disagreement |
| Above 0.20 | High average disagreement |

These thresholds are project-specific analytical guidelines rather than universal industry standards.

> **Business insight:** Different AI solutions may generate different customer satisfaction indicators from identical feedback. Businesses should account for this variability when using AI-generated sentiment scores to support operational decisions.

### 5.2 Prediction Coverage

Prediction coverage measures the proportion of unique reference reviews for which an AI solution generates a sentiment score for a particular category.

The evaluation uses **49 unique reference reviews**.

![Prediction Coverage](visualizations/prediction_coverage.png)

| Category | Ollama | Groq |
|---|---:|---:|
| Food | 95.9% | 93.9% |
| Service | 61.2% | 63.3% |
| Price | 8.2% | 8.2% |
| Ambience | **65.3%** | **24.5%** |
| Overall | 98.0% | 89.8% |

Ollama demonstrates a substantial advantage in ambience prediction coverage, exceeding Groq by **40.8 percentage points**.

> **Business insight:** Relying exclusively on one AI solution may limit the breadth of customer experience insights available to management. However, higher prediction coverage does not necessarily indicate more accurate or relevant predictions.

### 5.3 Qualitative Disagreement Analysis

Individual predictions were investigated to understand how differently the AI solutions interpret customer feedback.

| Customer Feedback | Ollama | Groq | Absolute Difference |
|---|---:|---:|---:|
| Mixed customer experience | +0.50 | −0.30 | 0.80 |
| Underwhelming food experience | −0.70 | 0.00 | 0.70 |
| Disappointing food experience | −0.90 | −0.50 | 0.40 |

These examples demonstrate differences in sentiment direction and intensity, particularly when feedback contains nuanced or mixed customer experiences.

The analysis highlights the importance of qualitative investigation alongside quantitative performance metrics.

## 6. Operational Efficiency & Scalability

### Processing Speed Benchmark

| Performance Indicator | Ollama | Groq |
|---|---:|---:|
| Average processing time per review | 4.42 sec | 0.72 sec |
| Projected time for 50,000 reviews | 61.4 hrs | 10.0 hrs |
| Deployment | Local | Cloud |

Groq processes reviews approximately **6.1 times faster** than Ollama in the observed experimental setup.

The processing time distribution also indicates that Groq delivers more consistent response times, while Ollama exhibits greater variability and several latency outliers.

### Production Workload Simulation

To evaluate potential business scalability, a workload of 50,000 customer reviews was simulated using the observed average processing times.

![Projected Processing Time](visualizations/processing_time.png)

The projected results demonstrate:

- **51.4 hours** of processing time saved.
- **83.7%** reduction in processing duration.
- Potential for shorter reporting cycles.
- Faster access to customer insights.
- Improved operational responsiveness.

These results represent a sequential-processing simulation rather than an actual production deployment.

> **Business insight:** Cloud-based inference presents a significant operational advantage for businesses that prioritize timely customer insights and high-volume feedback processing.

## 7. Economic Evaluation

The economic analysis evaluates the trade-off between cloud API expenditure and local computing requirements.

| Cost Indicator | Ollama | Groq |
|---|---|---|
| External API expenditure | None for local inference | $11.67 projected |
| Computing requirements | Local hardware | Cloud inference |
| Projected processing duration | 61.4 hours | 10.0 hours |
| Additional considerations | Electricity, hardware depreciation and maintenance | API pricing, connectivity and rate limits |

The projected Groq API expenditure for 50,000 customer reviews is calculated using observed average token consumption and the following assumed pricing:

| Token Type | Assumed Cost per Million Tokens |
|---|---:|
| Input tokens | $0.075 |
| Output tokens | $0.30 |

The estimated API expenditure is **$11.67**, equivalent to approximately **$0.00023 per review**.

Actual expenditure may vary depending on model selection, token consumption and provider pricing.

> **Business insight:** Although local inference eliminates external API charges, it requires longer hardware utilization. Cloud inference offers a potentially attractive trade-off between direct expenditure, processing speed and operational responsiveness.

## 8. Strategic Business Recommendation

Based on the analytical and operational findings, this project recommends piloting a hybrid AI deployment strategy.

```mermaid
flowchart TD
    A[Incoming Customer Reviews] --> B[Groq Primary Processing]
    B --> C{Requires Further Review?}
    C -->|No| D[Structured Sentiment Data]
    C -->|Yes| E[Ollama Complementary Analysis]
    E --> F[Reconciliation and Quality Checks]
    F --> D
    D --> G[Business Intelligence Reporting]
    G --> H[Management Decision-Making]
```

*Conceptual architecture for the proposed hybrid strategy; not an implemented production pipeline.*

### Groq — Primary Processing

- High-volume customer review analysis.
- Routine sentiment reporting.
- Business intelligence workflows requiring rapid processing.
- Scalable customer feedback analysis.

### Ollama — Complementary Analysis

- Reassessment of unscored sentiment categories.
- Additional analysis of ambience-related feedback.
- Investigation of ambiguous customer experiences.
- Local inference when data-handling requirements favor local processing.

### Continuous Performance Monitoring

- Sentiment scoring consistency.
- Prediction coverage.
- Processing latency.
- Operational expenditure.
- Agreement with human reference labels.

The proposed strategy aims to combine cloud processing efficiency with broader local prediction coverage, supporting more comprehensive and timely business intelligence.

## 9. Data Quality & Evaluation Limitations

Responsible AI evaluation requires transparency about methodological limitations.

- The comparative evaluation is based on 49 unique reference reviews, limiting generalizability.
- Inter-model MAE measures scoring disagreement rather than absolute accuracy against human judgment.
- Prediction coverage does not independently establish recall or prediction correctness.
- The MAE interpretation thresholds are project-specific rather than universal standards.
- Processing times and API expenditure for 50,000 reviews are extrapolated estimates.
- Operational performance depends on hardware, model configuration, connectivity and workload characteristics.
- The recommended hybrid deployment strategy has not yet been experimentally validated.

### Future Improvements

- Expand the human-labeled reference dataset.
- Evaluate aspect-level precision, recall and F1 scores.
- Investigate agreement with human annotations.
- Experimentally validate the proposed hybrid deployment strategy.
- Measure actual hardware energy consumption.
- Automate customer review ingestion and sentiment processing.
- Develop an interactive business intelligence dashboard.
- Connect portfolio visualizations directly to analytical outputs.

## 10. Repository Structure

```text
velox-sentiment/
│
├── data/
│   ├── GROUND TRUTH Restaurant_review_sample_50.csv
│   ├── groq_aspects.csv
│   ├── groq_metadata.csv
│   ├── olama_metadata_review.csv
│   ├── ollama_sentiment_review.csv
│   ├── restaurant_reviews_sample_50.csv
│   └── reviews_to_label.csv
│
├── notebooks/
│   ├── Aspect_Based_Food.ipynb
│   ├── ground truth .ipynb
│   ├── Human VS AI Restaurant Accuracy Metrics.ipynb
│   ├── Ollama VS Groq Restaurant Accuracy Metrics.ipynb
│   ├── Operational_metrics_Ollama_Groq.ipynb
│   ├── Restaurant_review_groq.ipynb
│   └── Portfolio_Visualizations.ipynb
│
├── visualizations/
│   ├── processing_time.png
│   ├── prediction_coverage.png
│   └── sentiment_disagreement.png
│
├── .gitignore
├── environment.yml
├── FInal Report .pdf
└── README.md
```

### Explore the Analysis

| Notebook | Description |
|---|---|
| [Aspect-Based Sentiment Analysis](notebooks/Aspect_Based_Food.ipynb) | Aspect-level sentiment extraction |
| [Human Reference Data](notebooks/ground%20truth%20.ipynb) | Human-labeled reference dataset preparation |
| [Groq Sentiment Analysis](notebooks/Restaurant_review_groq.ipynb) | Cloud-based AI sentiment extraction |
| [Human vs. AI Evaluation](notebooks/Human%20VS%20AI%20Restaurant%20Accuracy%20Metrics.ipynb) | Comparison against human reference labels |
| [Ollama vs. Groq Evaluation](notebooks/Ollama%20VS%20Groq%20Restaurant%20Accuracy%20Metrics.ipynb) | Scoring consistency and prediction coverage |
| [Operational Metrics](notebooks/Operational_metrics_Ollama_Groq.ipynb) | Processing speed, scalability and economic analysis |
| [Portfolio Visualizations](notebooks/Portfolio_Visualizations.ipynb) | Visual communication of reported analytical findings |

## 11. Getting Started

### Clone the Repository

```bash
git clone https://github.com/yeremiaalexander/velox-sentiment.git
cd velox-sentiment
```

### Create the Python Environment

The project dependencies are documented in `environment.yml`.

```bash
conda env create -f environment.yml
```

Activate the environment using the name specified in the environment configuration file.

### AI Configuration

To reproduce local and cloud inference, users will need:

- A functioning Ollama installation.
- The appropriate local LLM.
- A valid Groq API key.
- The configured Python environment.

Store API credentials securely in a local `.env` file and follow the configuration requirements in the inference notebooks.

API credentials are intentionally excluded from this repository.

The existing analytical datasets allow users to explore the reported results without necessarily repeating the inference process.

## 12. Skills Demonstrated

### Data Analytics

- Data cleaning and transformation
- Exploratory data analysis
- Data quality validation
- Statistical analysis
- Performance benchmarking
- Data visualization
- Analytical problem-solving

### Artificial Intelligence

- Large Language Models
- Natural Language Processing
- Aspect-based sentiment analysis
- Local and cloud inference
- AI performance evaluation
- Qualitative error analysis

### Business Analytics

- Operational efficiency analysis
- Cost-benefit assessment
- Scalability evaluation
- Customer experience analytics
- Business intelligence
- Evidence-based strategic recommendations

### Professional & Technical Practices

- Version control with Git and GitHub
- Environment management
- Technical documentation
- Secure credential management
- Transparent reporting of analytical limitations
- Communicating technical findings to business stakeholders

## 13. About the Author

**Yeremia Alexander**

Data Analytics & AI professional in training with an academic background in Economics and a Master's degree in International Marketing.

My interests lie at the intersection of data analytics, artificial intelligence and business strategy, with a particular focus on transforming complex data into meaningful insights that support business decisions.

Currently seeking a **mandatory internship in Data Analytics, Business Analytics, Business Intelligence or Applied AI in Germany**, where I can contribute analytical thinking, technical skills and a business-oriented perspective.

[![GitHub](https://img.shields.io/badge/GitHub-Profile-181717?style=flat&logo=github)](https://github.com/yeremiaalexander)

---

*Transforming data into insights, insights into decisions, and decisions into business value.*
