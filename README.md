# Google Summer of Code 2025 - Final Project Report

**Project Title:** Dockerized Data Processing Pipeline for Medical Imaging
**Student:** Usman Akinyemi
**Organization:** [Open Science Initiative for Perfusion Imaging (OSIPI)](https://osipi.ismrm.org/)
**Project Pull Request:** https://github.com/OSIPI/TF2.4_IVIM-MRI_CodeCollection/pull/112
**Mentors:**

- Eric Peterson ([LinkedIn](https://www.linkedin.com/in/etpeterson/))
- Luis Torres ([LinkedIn](https://www.linkedin.com/in/luigibytes/))  
  **Project Link:** https://summerofcode.withgoogle.com/programs/2025/projects/wBCitF8F  
  **Duration:** May 2025 - August 2025

## Executive Summary

I successfully developed a modular, containerized pipeline for medical image processing, specifically implementing IVIM (Intravoxel Incoherent Motion) analysis with comprehensive DICOM and NIfTI support. My solution provides researchers and clinicians with a user-friendly web interface to define and execute complex medical imaging workflows through Directed Acyclic Graphs (DAGs) orchestrated by Kaapana, Docker, and Airflow.

## Project Objectives

My primary goal was to create a flexible, scalable medical image processing platform that enables:

1. **Multi-format Support**: Handle both DICOM and NIfTI input formats seamlessly
2. **Workflow Orchestration**: Implement DAG-based task dependencies for complex processing pipelines
3. **Algorithm Flexibility**: Support multiple IVIM fitting algorithms (18+ implementations)
4. **User-Friendly Interface**: Provide web-based workflow configuration and execution
5. **Containerized Architecture**: Ensure reproducibility and scalability through Docker containers
6. **Healthcare Integration**: Leverage Kaapana for healthcare-specific orchestration and visualization

## Technical Architecture

### System Components

The implemented solution I developed consists of three main architectural layers:

#### 1. Processing Containers (`processing-containers/`)

**DICOM to NIfTI Converter** (`dicom_to_nifti/`)

- Converts DICOM series to NIfTI format with metadata preservation
- Extracts diffusion parameters (b-values and b-vectors) from DICOM headers
- Handles complex DICOM structures and ensures data integrity

**IVIM Fitting Engine** (`ivim-fitting-method/`)

- Implements 18 different IVIM fitting algorithms from OSIPI Task Force 2.4
- Supports algorithms including:
  - `ASD_MemorialSloanKettering_QAMPER_IVIM`
  - `ETP_SRI_LinearFitting`
  - `IAR_LU_biexp`
  - `OGC_AmsterdamUMC_Bayesian_biexp`
  - `OJ_GU_seg` (default algorithm)
- Generates parametric maps for perfusion fraction (f), pseudo-diffusion coefficient (Dp), and diffusion coefficient (D)

#### 2. Workflow Orchestration (`extension/`)

**Airflow DAG Implementation**

- `dag_ivim-fitting_method.py`: Main workflow definition with intelligent branching
- Custom operators for specialized medical imaging tasks
- Dynamic UI form generation for user configuration
- Resource management and error handling

**Custom Operators**

- `DicomToNiftiOperator.py`: Manages DICOM conversion tasks
- `MyIvimFittingOperator.py`: Orchestrates IVIM algorithm execution

#### 3. Deployment Configuration

**Helm Chart Structure**

- `Chart.yaml`: Metadata and versioning
- `values.yaml`: Default configuration parameters
- `requirements.yaml`: Dependency management for Kaapana integration

### Workflow Execution Paths

I designed the system to implement intelligent branching based on input data type:

#### NIfTI Processing Path

![NIfTI Processing Path](./nifti_processing_path.png)

1. **User Upload**: Files uploaded to MinIO storage (`uploads/Data/` bucket)
2. **Download Data**: MinIO operator retrieves NIfTI, bval, and bvec files
3. **IVIM Fitting**: Direct processing using selected algorithm
4. **Results Upload**: Parametric maps uploaded to MinIO storage
5. **Cleanup**: Temporary files removed from compute nodes

#### DICOM Processing Path

![DICOM Processing Path](./dicom_processing_path.png)

1. **User Upload**: DICOM files uploaded via dataset upload component
2. **Get Input**: Retrieval of DICOM series from user selection
3. **DICOM to NIfTI**: Conversion with automatic parameter extraction
4. **IVIM Fitting**: Processing using extracted diffusion parameters
5. **Results Upload**: Generated parametric maps stored in MinIO
6. **Cleanup**: Resource cleanup and temporary file removal

## Implementation Details

I implemented several key technical features to ensure robust performance:

#### 1. Intelligent Path Selection

I designed the workflow to automatically determine the appropriate processing path based on user input:

```python
def choose_upload_type(**context):
    wf_form = context["dag_run"].conf.get("workflow_form", {})
    upload_type = wf_form.get("upload_type", "nifti")
    if upload_type == "dicom":
        return "get_input"  # Triggers DICOM path
    return "download-data"  # Triggers NIfTI path
```

#### 2. Robust File Handling

I implemented comprehensive file management with error handling:

- Automatic file format validation
- Metadata extraction and preservation
- Resource cleanup and optimization

#### 3. Algorithm Integration

My integration with OSIPI standardized implementations ensures:

- Reproducible results across different research groups
- Standardized parameter extraction methods
- Comprehensive algorithm validation

### User Interface Implementation

#### Workflow Configuration Form

![Algorithm Selection](./ivim_algorithm.png)

I designed the workflow to provide an intuitive configuration interface with:

| Parameter               | Description                          | Usage                       |
| ----------------------- | ------------------------------------ | --------------------------- |
| **Upload Type**         | Choose between NIfTI or DICOM input  | Required for path selection |
| **Source Files**        | Comma-separated paths for NIfTI data | NIfTI workflow only         |
| **Dataset Name**        | DICOM dataset selection              | DICOM workflow only         |
| **Algorithm**           | IVIM fitting method selection        | 18+ available options       |
| **Affine Matrix**       | Optional transformation matrix       | Advanced users              |
| **Algorithm Arguments** | Additional parameters                | Algorithm-specific tuning   |

#### Data Upload Interfaces

**NIfTI Data Upload**

![NIfTI Upload Interface](./upload_nifti_data.png)

Users upload NIfTI files, b-value files, and b-vector files directly to MinIO storage through the integrated file management interface.

**DICOM Data Upload**

![DICOM Upload Interface](./upload_dicom_data.png)

DICOM data is uploaded as ZIP archives through the dataset upload component, which automatically organizes and indexes the medical imaging data.

#### Dataset Selection

![Dataset Selection Interface](./dicom_data.png)

The workflow provides dropdown selection for previously uploaded DICOM datasets, streamlining the user experience for repeated analysis.

## Workflow Monitoring and Visualization

### Airflow Integration

![Airflow Monitoring](./airflow_nifti.png)

I integrated the system with Airflow for comprehensive workflow monitoring:

- Real-time task status visualization
- Detailed execution logs and error tracking
- Resource utilization monitoring
- Task dependency visualization

### Results Management

**NIfTI Workflow Output**

![NIfTI Results](./nifti_workflow_out.png)

Results are automatically organized in MinIO storage with clear naming conventions and metadata preservation.

**DICOM Workflow Output**

![DICOM Results](./dicom_workflow_out.png)

DICOM processing results include both original converted NIfTI files and generated parametric maps for comprehensive analysis.

### My Technical Achievements

### 1. Containerization and Orchestration

- **Docker Implementation**: All components containerized for consistency and reproducibility
- **Kubernetes Deployment**: Scalable deployment using Helm charts
- **Airflow Integration**: Sophisticated DAG-based workflow orchestration
- **Resource Management**: Efficient memory and CPU allocation for medical imaging workloads

### 2. Medical Imaging Standards Compliance

- **DICOM Compatibility**: Full support for medical imaging standards
- **NIfTI Integration**: Seamless handling of neuroimaging data formats
- **Metadata Preservation**: Maintains critical medical imaging metadata throughout processing
- **OSIPI Standardization**: Implementation of standardized IVIM algorithms

### 3. User Experience Design

- **Intuitive Interface**: Web-based configuration with minimal technical complexity
- **Flexible Input Options**: Support for multiple data formats and upload methods
- **Progress Monitoring**: Real-time workflow execution tracking
- **Result Accessibility**: Integrated storage and retrieval system

### 4. Scalability and Performance

- **Modular Architecture**: Independent containers for different processing stages
- **Resource Optimization**: Configurable memory and CPU limits
- **Parallel Processing**: Support for concurrent workflow execution
- **Storage Integration**: Efficient data management through MinIO

## Installation and Deployment

### Prerequisites

The system requires:

- Kaapana platform installation
- Docker registry access (GitLab recommended)
- Kubernetes cluster with Helm support
- Sufficient computational resources for medical imaging processing

### Deployment Process

1. **Container Building**: Build and push processing containers to registry
2. **Chart Packaging**: Package Helm chart with appropriate configurations
3. **Platform Deployment**: Deploy through Kaapana extension mechanism
4. **Workflow Activation**: Enable workflow in project management interface

The complete installation process is documented in the [Workflow Installation](https://github.com/Unique-Usman/TF2.4_IVIM-MRI_CodeCollection/blob/usman/kaapana_ivim_osipi/kaapana_ivim_osipi/INSTALL_WORKFLOW.md).

## Usage and Impact [Usage Docs](https://github.com/Unique-Usman/TF2.4_IVIM-MRI_CodeCollection/blob/usman/kaapana_ivim_osipi/kaapana_ivim_osipi/README.md)

### Target Users

- **Medical Researchers**: Conducting IVIM analysis for research studies
- **Clinical Radiologists**: Analyzing perfusion and diffusion parameters
- **Image Processing Specialists**: Developing and validating new algorithms
- **Healthcare IT Professionals**: Implementing standardized imaging workflows

### Use Cases

1. **Research Applications**: Multi-center studies requiring standardized IVIM analysis
2. **Clinical Workflow**: Routine perfusion imaging analysis in healthcare settings
3. **Algorithm Development**: Testing and validation of new IVIM fitting methods
4. **Educational Purposes**: Teaching medical imaging concepts with hands-on tools

### Benefits Delivered

- **Standardization**: Consistent IVIM analysis across different institutions
- **Accessibility**: User-friendly interface reduces technical barriers
- **Reproducibility**: Containerized approach ensures consistent results
- **Efficiency**: Automated workflows reduce manual processing time
- **Scalability**: Cloud-native architecture supports growing data volumes

## Technical Challenges and Solutions

### Challenge 1: Multi-Format Input Handling

**Problem**: Supporting both DICOM and NIfTI inputs required different processing pipelines while maintaining consistent outputs.

**Solution**: Implemented intelligent branching logic using Airflow's `BranchPythonOperator` to automatically select appropriate processing paths based on input type, ensuring seamless user experience regardless of data format.

### Challenge 2: Limited Kaapana Documentation and Reverse Engineering

**Problem**: One of the most significant challenges I faced was the lack of extensive documentation on creating workflows in Kaapana. The available documentation was insufficient for implementing complex medical imaging pipelines, requiring substantial reverse engineering of existing workflows and frequent consultation with the Kaapana development team.

**Solution**: I adopted a systematic approach to understanding Kaapana's architecture through:

- Analyzing existing workflow implementations to understand patterns and best practices
- Maintaining constant communication with the Kaapana team for clarification and guidance
- Documenting my findings and solutions for future developers facing similar challenges
- Building relationships with the development community to accelerate problem-solving

This experience taught me the importance of persistence and resourcefulness when working with emerging platforms that may lack comprehensive documentation.

### Challenge 3: Infrastructure and Resource Limitations

**Problem**: I encountered significant memory limitations on my initial Azure-based development environment, which prevented proper testing and development of memory-intensive medical imaging algorithms. The resource constraints were blocking progress on core functionality.

**Solution**: I successfully migrated my development environment multiple times to address resource limitations:

- **Initial Migration**: Moved from Azure to Google Cloud Platform (GCP) for better resource allocation
- **Final Setup**: Transitioned to a dedicated machine environment set up by my mentor Luis Torres, which provided the necessary computational resources for the remainder of the internship

This challenge taught me the critical importance of having appropriate infrastructure for medical imaging development and the value of flexible deployment strategies.

### Challenge 4: Learning-While-Developing Approach

**Problem**: Starting the project without complete knowledge of all required technologies (Kaapana, Airflow DAGs, medical imaging standards) while facing tight deadlines and complex technical requirements.

**Solution**: I embraced a learning-while-developing methodology that proved highly effective:

- **Incremental Learning**: Tackled one component at a time, building knowledge progressively
- **Practical Application**: Applied new concepts immediately in the project context
- **Mentor Guidance**: Leveraged mentor expertise to accelerate learning in critical areas
- **Documentation**: Continuously documented learnings to solidify understanding

This approach taught me that starting without 100% knowledge is not only acceptable but often necessary in rapidly evolving technical domains. The key is maintaining momentum while building competency.

### Challenge 5: Algorithm Integration

**Problem**: Integrating 18+ different IVIM algorithms from various research groups while maintaining standardized interfaces.

**Solution**: Leveraged OSIPI Task Force 2.4 standardized implementations and created wrapper interfaces that normalize algorithm inputs and outputs, ensuring consistent parameter extraction across all methods.

### Challenge 6: Communication and Documentation Discipline

**Problem**: Maintaining clear communication channels with mentors and team members while documenting complex technical decisions and implementations in a fast-paced development environment.

**Solution**: I implemented structured communication practices based on mentor guidance:

- **Regular Documentation**: Maintained detailed logs of technical decisions, challenges, and solutions
- **Proactive Communication**: Established regular check-ins and progress updates with mentors
- **Knowledge Sharing**: Created comprehensive documentation not just for end users, but for future developers
- **Problem Articulation**: Learned to clearly describe technical challenges to facilitate effective mentor support

This discipline proved invaluable for project success and established practices I will carry forward in future development work.

## Code Quality and Documentation

Throughout the project, I ensured comprehensive documentation:

- **Installation Guides**: Comprehensive setup instructions for different deployment scenarios
- **User Manuals**: Step-by-step usage guides with visual examples
- **Technical Documentation**: Detailed architecture and implementation documentation
- **API Documentation**: Complete operator and function documentation

### Code Organization

- **Modular Design**: Clear separation of concerns between components
- **Error Handling**: Comprehensive error checking and recovery mechanisms
- **Logging**: Detailed logging for debugging and monitoring
- **Configuration Management**: Flexible parameter handling and validation

## Future Enhancements

1. Improve the code implementation and reduce repeated codes.
2. Do multiple and comprehensive testing.

## Learning Outcomes

This project provided me valuable experience in:

### Technical Skills

- **Container Orchestration**: Advanced Docker and Kubernetes implementation
- **Workflow Management**: Airflow DAG development and optimization
- **Medical Imaging**: DICOM and NIfTI format handling and processing
- **Web Development**: User interface design for scientific applications
- **DevOps Practices**: CI/CD pipeline implementation and deployment automation

### Domain Knowledge

- **Medical Imaging Standards**: Deep understanding of DICOM and NIfTI specifications
- **IVIM Analysis**: Comprehensive knowledge of diffusion-weighted imaging analysis
- **Healthcare IT**: Experience with medical imaging workflow requirements

## Project Management and Mentorship

### Mentor Guidance

This project benefited immensely from the guidance of two experienced mentors:

**Eric Peterson** ([LinkedIn Profile](https://www.linkedin.com/in/etpeterson/))

**Luis Torres** ([LinkedIn Profile](https://www.linkedin.com/in/luigibytes/))

The collaborative mentorship approach ensured both technical excellence and practical applicability of the solution. Regular weekly meetings provided continuous feedback and direction, while the mentors' complementary expertise in medical imaging and platform engineering created a well-rounded development experience.

## Documentation and Outreach

### Project Blogging and Communication

Throughout my project duration, I documented progress through regular blog posts and community updates:

#### My Development Blog Posts

Checkout my blog -> [My blog](https://uniqueusman.hashnode.dev/)

## Community Impact

### Open Source Contribution

My project contributes to the open-source medical imaging ecosystem by:

- **Standardization**: Implementing OSIPI standardized algorithms
- **Accessibility**: Lowering barriers to advanced medical imaging analysis
- **Reproducibility**: Providing containerized, version-controlled analysis tools
- **Education**: Enabling educational use of sophisticated imaging algorithms

### Research Enablement

The platform enables:

- Multi-center collaborative research with standardized analysis
- Rapid prototyping of new IVIM algorithms
- Comparative studies across different fitting methods
- Quality assurance in clinical imaging workflows

## Conclusion

The IVIM Fitting Method Workflow successfully achieves all primary objectives I set forth in the Google Summer of Code project proposal. My implementation delivers a robust, scalable, and user-friendly platform for medical image processing that addresses real-world needs in healthcare and research.

### My Key Accomplishments

1. **Complete Implementation**: Fully functional workflow supporting both DICOM and NIfTI inputs
2. **Algorithm Integration**: Successfully integrated 18+ standardized IVIM fitting algorithms
3. **User Experience**: Intuitive web interface requiring minimal technical expertise
4. **Documentation**: Comprehensive guides for installation, usage, and technical implementation
5. **Testing and Validation**: Thorough testing across different input formats and algorithms

### Impact and Future

My work establishes a foundation for broader medical imaging workflow automation and standardization. The modular architecture I developed enables easy extension to additional imaging modalities and analysis methods, supporting the growing needs of the medical imaging research community.

The successful completion of my project demonstrates the potential for open-source solutions to address complex challenges in medical imaging, providing accessible tools that advance both research capabilities and clinical practice.

---

**Repository Links:**

- Kaapana Installation Guide: [INSTALL_KAAPANA.md](https://github.com/Unique-Usman/TF2.4_IVIM-MRI_CodeCollection/blob/usman/kaapana_ivim_osipi/kaapana_ivim_osipi/INSTALL_KAAPANA.md)
- Workflow Installation: [INSTALL_WORKFLOW.md](https://github.com/Unique-Usman/TF2.4_IVIM-MRI_CodeCollection/blob/usman/kaapana_ivim_osipi/kaapana_ivim_osipi/INSTALL_WORKFLOW.md)
- User Guide: [README.md](https://github.com/Unique-Usman/TF2.4_IVIM-MRI_CodeCollection/blob/usman/kaapana_ivim_osipi/kaapana_ivim_osipi/README.md)
- Technical Documentation: [TECHNICAL.md](https://github.com/Unique-Usman/TF2.4_IVIM-MRI_CodeCollection/blob/usman/kaapana_ivim_osipi/kaapana_ivim_osipi/TECHNICAL.md)

**Acknowledgments:**
Special thanks to my mentors Eric Peterson and Luis Torres for their invaluable guidance and expertise throughout this project. Gratitude to the OSIPI Task Force 2.4 for standardized algorithm implementations, the Kaapana development team for platform support, and the Google Summer of Code program for enabling this impactful project. Additional appreciation to the open-source medical imaging community for feedback, testing, and collaborative development support.
