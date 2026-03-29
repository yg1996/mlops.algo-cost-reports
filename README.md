# Algo Services Cost Analysis

Interactive cost analysis dashboards for algo-prod-eus2 Kubernetes cluster services using the new keda-ml-brain autoscaler.

## 📊 Live Dashboards

- **[Main Dashboard](index.html)** - Overview and navigation
- **[GPU Deployments](gpu_deployments_autoscaler_6m.html)** - 5 GPU services, 6-month analysis
- **[CPU Deployments](cpu_deployments_autoscaler_6m.html)** - 6 CPU services with migration impact

## 🎯 Key Findings

### GPU Services
- **5 services** analyzed over 6 months
- **$256.8K** total GPU costs
- Services: active-speaker, concept-detector, logo-detection, structured-segments, stt-va-queue

### CPU Services
- **6 services** analyzed over 16 weeks
- **$87.0K** allocated costs
- **Average 55.8% cost reduction** after migration
- Services: face-recognition-openvino, structured-segments-cpu, ocr, concept-detector-cpu, basketball-shot-detection-cpu, keda-ml-brain

### Migration Impact
- **face-recognition-openvino**: -45.6% cost reduction
- **structured-segments-cpu**: -57.6% cost reduction
- **ocr**: -64.3% cost reduction
- **Estimated annual savings**: ~$176K

## 🔍 Features

- Interactive Chart.js visualizations
- Weekly cost breakdown tables
- Before/after migration comparisons
- Migration date markers
- Dark theme UI
- Responsive design

## 📅 Analysis Period

- **GPU**: September 2025 - March 2026 (6 months)
- **CPU**: December 2025 - March 2026 (16 weeks)

## 🏗️ Data Sources

- **Snowflake**: Azure billing data and Prometheus metrics
- **Coralogix**: Pod-to-node mapping and KEDA metrics
- **Git History**: Migration dates from scaled-object.yaml commits

---

*Last Updated: March 29, 2026*  
*Cluster: algo-prod-eus2*