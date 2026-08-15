# KLA-RECON

## Degradation-Aware AI Framework for Semiconductor Image Restoration

KLA-RECON is a proposed AI-based image restoration framework for the
SEMICON India 2026 Hackathon.

The objective is to restore degraded noisy and low-resolution semiconductor
inspection images into clean high-resolution images.

## Problem

The challenge involves three degradation mechanisms:

- Speckle noise
- Additive Gaussian noise
- Downsampling

The degradation mechanisms may occur in any order.

## Proposed Approach

KLA-RECON proposes a degradation-aware hybrid restoration architecture
combining:

- CNN-based feature extraction
- Residual learning
- Attention-based feature refinement
- Adaptive feature fusion
- Resolution recovery

## Planned Evaluation

The solution will be evaluated using:

- PSNR
- SSIM
- LPIPS
- End-to-end inference runtime

## Technology Stack

- Python
- PyTorch
- NumPy
- OpenCV
- CUDA

## Project Status

Phase 1 – Solution Proposal

Implementation and experimental validation are planned as the next
development phase.
