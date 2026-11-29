<p align="center">
  <img src="docs/readme/project-art.webp" alt="Calculator workbook linking ratio calculations with a company comparison" width="220">
</p>

<h1 align="center">Kaynes Financial Dashboard · Streamlit</h1>

<p align="center"><strong>Keep the workbook, ratio calculations, and interactive company comparison in the same reproducible project.</strong></p>

A Python and Streamlit implementation of the Kaynes Technology and Bharat Electronics financial comparison. It reads an Excel workbook, converts source figures into a consistent representation, and renders the resulting ratios and charts in a tabbed dashboard.

## Run the dashboard

Install the dependencies in an active Python virtual environment, then open the Streamlit app. Keep the included workbook in the repository root for the local extraction path.

```sh
python -m pip install -r requirements.txt
python -m streamlit run financial_dashboard.py
```

Follow the [quick start](QUICKSTART.md) for Docker and local setup. [Render configuration](render.yaml) records a deployment option.

## Trace the calculations

[data_extractor.py](data_extractor.py) reads source figures from the workbook. [financial_calculator.py](financial_calculator.py) and [chart_components.py](chart_components.py) separate ratio logic and presentation. The report describes a historical comparison based on the included workbook.

## Author

**Author** [Suraj Kumar](https://github.com/Suraj-creation). Released under the [MIT License](LICENSE).

## License

See the [repository license](LICENSE).
