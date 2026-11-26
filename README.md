# Sharpening Precipitation Nowcasts with Deep Learning: Architecture-Dependent Effects of Loss Functions

Project page for our paper at the **NeurIPS 2026 Workshop: Tackling Climate Change with Machine Learning** (Sydney, 11 December 2026).

**Authors:** Anjani Sarawagi, Abhigyan Chakraborty, Shruti Upadhyaya
Department of Civil Engineering, IIT Hyderabad, and [MEGHA Lab](https://meghalab.in/)

- Project page: https://anjani-sarawagi.github.io/facl-nowcasting/
- Paper (OpenReview): https://openreview.net/forum?id=Pnf0dNFV31
- NeurIPS page and slides: https://neurips.cc/virtual/2026/loc/sydney/174623

## Summary
We compare the mean squared error (MSE) loss with the Fourier Amplitude and Correlation Loss (FACL; Yan et al., NeurIPS 2024) for rainfall nowcasting with NASA IMERG satellite data over the Indian monsoon, using ConvLSTM and a Spatiotemporal UNet. FACL raised the UNet's heavy-rain skill (FSS) from 0.006 to 0.667, but changed ConvLSTM only slightly (0.546 to 0.575): the benefit of a loss function depends on the architecture.

## Citation
```bibtex
@inproceedings{sarawagi2026sharpening,
  title     = {Sharpening Precipitation Nowcasts with Deep Learning:
               Architecture-Dependent Effects of Loss Functions},
  author    = {Sarawagi, Anjani and Chakraborty, Abhigyan and Upadhyaya, Shruti},
  booktitle = {NeurIPS 2026 Workshop on Tackling Climate Change with Machine Learning},
  year      = {2026},
  url       = {https://openreview.net/forum?id=Pnf0dNFV31}
}
```

## Contact
ce23btech11007@iith.ac.in
