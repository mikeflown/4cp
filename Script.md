using UnityEngine;
using UnityEngine.UI;
using TMPro;

public class GameTimer : MonoBehaviour
{
    [SerializeField] private Image radialImage;
    [SerializeField] private Button startButton;
    [SerializeField] private TextMeshProUGUI launchCounterText;
    [SerializeField] private float radialDuration = 8f;
    [SerializeField] private Image linearBar;
    [SerializeField] private TextMeshProUGUI resourceText;
    [SerializeField] private float linearCycleTime = 10f;
    [SerializeField] private int resourcePerCycle = 3;
    [SerializeField] private int costToStart = 5;

    private int launchCount = 0;
    private int resources = 0;
    private bool isRadialRunning = false;

    void Start()
    {
        radialImage.fillAmount = 1f;
        linearBar.fillAmount = 0f;
        UpdateResourceUI();
        UpdateButtonState();

        startButton.onClick.AddListener(OnStartRadialTimer);
    }

    void Update()
    {
        linearBar.fillAmount += Time.deltaTime / linearCycleTime;
        if (linearBar.fillAmount >= 1f)
        {
            linearBar.fillAmount = 0f;
            resources += resourcePerCycle;
            UpdateResourceUI();
            UpdateButtonState();
        }
    }
    private void OnStartRadialTimer()
    {
        if (isRadialRunning || resources < costToStart) return;

        resources -= costToStart;
        UpdateResourceUI();
        UpdateButtonState();
        StartCoroutine(RunRadialTimer());
    }
    System.Collections.IEnumerator RunRadialTimer()
    {
        isRadialRunning = true;
        launchCount++;
        launchCounterText.text = launchCount.ToString();

        float timeLeft = radialDuration;
        while (timeLeft > 0)
        {
            timeLeft -= Time.deltaTime;
            radialImage.fillAmount = timeLeft / radialDuration;
            yield return null;
        }

        radialImage.fillAmount = 1f;
        isRadialRunning = false;
        UpdateButtonState();
    }
    private void UpdateResourceUI()
    {
        if (resourceText)
            resourceText.text = resources.ToString();
    }
    private void UpdateButtonState()
    {
        startButton.interactable = (resources >= costToStart) && !isRadialRunning;
    }
}
